# Rabang Vitals MVP — 技術設計文件

*   **Author:** shihchi
*   **Status:** Approved (EGM 5-Stage Reviewed)
*   **Date:** 2026-12-24

---

## Overview

**Rabang Vitals** 是一款單人自用、無後端伺服器的 Android（Kotlin / Jetpack Compose / Room）個人健康恢復與動態訓練虛擬教練 App。名稱取自臺灣黑熊（*Ursus thibetanus formosanus*）胸前白色 V 字條紋的太魯閣語 **rabang**，結合英文 **Vitals**（生命徵象）。

系統透過官方 **Garmin Connect Personal API**（純 JSON 摘要端點）拉取個人近 28 天的生理指標、體重體脂與活動紀錄，於本地端以**純 Kotlin 確定性引擎**即時計算個人基準線、每日恢復分數、心血管負荷（TRIMP / EWMA-ACWR）與近 7 天肌群／Foster sRPE 疲勞帳本。接著由**雲端 Gemini API（BYOK）**提供多輪對話式虛擬教練，結合客觀數據、晨間主觀檢核與使用者預約項目，區分當日低意願屬「心理惰性（俗稱偷懶）」或「生理疲勞（局部／系統性）」，並產出可逐項挑選核准的未來 4 天（含今日 `D0..D3`）訓練計畫。

本設計文件涵蓋第一階段（MVP v0.1），目標於 1–2 週內交付上線，進行為期 **14 天的日常實測**，驗證這套系統在日常訓練決策中的參考價值。

### 專有名詞表（Glossary）

*   **BYOK（Bring Your Own Key）**：由使用者自行申請並填入個人 API 金鑰，App 無中介後端伺服器。
*   **HRV / `ln(HRV)`**：Heart Rate Variability（心率變異度）；取夜間 RMSSD（毫秒）的自然對數以常態化右偏分布。
*   **RHR（Resting Heart Rate）**：靜息心率（單位 bpm）。
*   **MAD（Median Absolute Deviation）與 Winsorize**：中位數絕對偏差，乘以常態一致性常數 `1.4826` 估計穩健離散度；Winsorize 指將超出邊界的極端值裁切至上下限（不刪除樣本），再計算基準中心。
*   **TRIMP（Training Impulse）**：Banister（1991）提出的指數型心血管訓練衝量。
*   **EWMA-ACWR**：Exponentially Weighted Moving Average – Acute:Chronic Workload Ratio（指數加權移動平均急慢性負荷比，Williams et al., 2017）。
*   **RPE / Foster sRPE**：Rating of Perceived Exertion（1–10 自覺運動強度）；Session RPE 為 `運動分鐘數 × RPE`（Foster et al., 2001）。
*   **Body Battery**：Garmin 裝置專有之 0–100 身體電量指標。
*   **DTO / PII**：Data Transfer Object（資料傳輸物件）／Personally Identifiable Information（個人可識別資訊）。
*   **Garmin 256 KB 空主體 `HTTP 500`**：Garmin Personal API 單次回應 JSON 超過約 256 KB 時，伺服器直接截斷並回傳空主體 `HTTP 500` 的已知限制。

---

## The Problem

目前使用 Garmin Connect 進行日常訓練管理時，存在四個實際決策斷點：

1.  **無法客觀區分「心理惰性」與「生理疲勞」**：早上醒來或下班後覺得不想練時，主觀感受常混雜心理惰性、工作壓力與生理疲勞。Garmin Connect 只呈現分散的原始數字（HRV、RHR、睡眠分數、Body Battery），沒有跨指標對照個人基準線與近期訓練紀錄的綜合判讀，導致兩種決策失誤：
    *   把「心理惰性」誤判成疲勞而跳過訓練，拖累階段目標（例如增重期漸進超負荷）。
    *   把「系統性過勞或局部肌群未恢復」當成偷懶而硬撐，提高受傷與過度訓練風險。
2.  **純有氧負荷模型看不見重訓的局部疲勞**：使用者的實際訓練常混合有氧運動（例如單車通勤、跑步）與同日重訓。僅靠心率計算的心血管負荷（TRIMP）會系統性低估重訓造成的肌肉與神經疲勞；若前三天已做過下半身重訓加上高量有氧，缺乏 7 天肌群與 sRPE 紀錄就會開出衝突課表。
3.  **缺少具上下文的動態 4 天調整機制**：靜態課表無法因應使用者事前預約的特定活動（例如某天預約單車騎乘、球類或休息日）因天候／行程臨時取消、前晚沒睡好、或當天實際改練其他項目而即時重整後續安排。
4.  **計畫與實際混用導致負荷重複計算**：若系統把「事前預約的未來運動／原訂課表」與「Garmin 實際同步進來的運動紀錄」混為一談，會重複計算訓練負荷，使疲勞評估失準。

---

## Goals

第一版（MVP v0.1）以「14 天個人日常實測」為驗證單位，達成以下可量化成功標準：

*   **G1 — 「心理惰性 vs. 生理疲勞」具依據的判讀價值**：
    *   教練每日評估皆輸出明確的結構化歸因（對應 4 個 `attribution_category`：`LIKELY_MENTAL_FRICTION`、`LOCAL_MUSCLE_FATIGUE`、`SYSTEMIC_FATIGUE`、`READY_TO_TRAIN`），並強制引用本地純 Kotlin 引擎算出的客觀數據（`ln(HRV)` z-score、`RHR` z-score、近 7 天目標肌群距上次小時數與 `exposed_srpe_7d`、心血管 ACWR）。
    *   14 天實測中，當使用者於晨間主觀檢核填報「猶豫要不要練／偏不想動」（`MotivationState` 為 `HESITANT` 或 `LOW_LAZY`）的日期，系統提供的判讀與調整建議被使用者標記為「有幫助（`HELPFUL`）」的比例達 **>= 80%**。
*   **G2 — 動態 4 天課表實用性與控制權**：
    *   使用者能透過多輪對話調整未來 4 天（`D0..D3`）建議，並以**逐項挑選核准**方式納入計畫清單；使用者自行預約的運動項目與休息日不得被 AI 未經確認覆蓋。
    *   14 天實測期間，使用者手動核准納入的計畫課表，於計畫卡點擊完成率達 **>= 70%**（排除天候等不可抗力取消）。
*   **G3 — 低操作耗時與同步穩定性**：
    *   前景開啟 App 觸發日常增量同步至完成本地即時計算的端對端耗時 **<= 15 秒**（不含首次 28 天回填）。
    *   重訓活動同步進 App 後，使用者完成「肌群＋RPE」重訓補標的單次操作時間 **<= 10 秒**。
    *   連續 14 天日常使用下，出現 **0 次**因 `MAD == 0`、缺值、`256 KB` 回應截斷或網路斷線導致的未預期崩潰（Crash）或空白畫面。
*   **G4 — 明確的隱私邊界與可追查性**：
    *   所有送往雲端 Gemini 的結構化資料快照完成 **100% 結構化去識別化**（零姓名、零 Garmin 帳號 ID、零 GPS 座標與活動自訂名稱），設定頁明確揭示免費層條款風險與自由文字欄位注意事項。
    *   本地保留 60 天原始 JSON 封存與 14 天輕量除錯事件，確保異常分數可於本地確定性重現，且 AI 排課脈絡可依快照與對話紀錄事後追查。

---

## Non-Goals

為控制 MVP 範圍並於 1–2 週內交付 14 天實測，以下項目明確排除於 MVP v0.1 之外：

*   **飲食與熱量追蹤**：不包含 MyFitnessPal CSV 匯入、餐食照片紀錄或 AI Vision 營養素估算。
*   **地端小模型整合**：不實作 Pixel 地端 Gemini Nano（ML Kit GenAI Prompt API / AICore），僅保留介面層設計空間。
*   **Garmin `.FIT` 二進位檔解析**：不引入 Garmin FIT SDK，不下載或解析 `.FIT` 檔內的逐秒心率與自動辨識重訓動作組數。
*   **進階睡眠與邊緣生理防呆**：不包含睡眠債／就寢推算（`SleepNeedCalculator`）、跨時區保護（Jet-Lag Guard）、SpO₂ 與呼吸頻率異常偵測、白天小睡折抵、社交時差計算，以及 Today/7D/30D 趨勢圖表。
*   **背景自動輪詢與手錶同步**：不實作 WorkManager 背景睡眠輪詢、同日活動結束後自動背景重評，以及 Garmin Connect IQ 手錶端摘要推送（`WatchSyncBridge`）。
*   **多用戶、備份與多穿戴平台實作**：不建置後端伺服器，不實作 Health Connect、Apple Health、Oura 或 MiBand 的實際資料源（僅保留薄型 `WearableDataSource` 介面），亦不提供雲端資料備份或 App 內原始 JSON 重播介面。

---

## Open Questions

以下技術未知項保留於設計過程中追蹤，其中 **OQ1 為凍結 Data 層實作前的硬性前置閘門**：

*   **OQ1（Day-0 硬性前置實測）**：作者實際佩戴的 Garmin 錶款在 `personal.connectapi.garmin.com` 下 7 類端點（`hrv`、`sleep`、`dailyHeartRate`、`bodyBattery`、`usersummary`、`weight`、`activitylist`）與 Token 換發端點的認證 Header／回應格式、確切 JSON 欄位名稱（包含確認 `rhr_bpm` 取自 `dailyHeartRate` 或 `usersummary`、`activitylist` 是否支援 `start/limit` 分頁與 `activity_type` 實際字串值）以及單次請求安全天數。必須先取得真實 JSON Fixture，才能鎖定 `GarminDtoMapper` 與分塊大小。
*   **OQ2（離散度下限參數微調）**：`MAD == 0` 防護所需的 `minDispersionFloor`（目前預設 RHR `1.0 bpm`、`ln(HRV)` `0.05`、Sleep Score `3.0`）需以 Day-0 拉取的作者 28 天真實資料驗證是否過鬆或過嚴。

---

## Critical User Journeys (CUJs)

### CUJ 1: 首次啟用、金鑰設定與近 28 天初始回填

*   **Given**: 使用者剛在 Android 手機安裝 Rabang Vitals，已從 Garmin Connect Web 取得個人 Personal API Key，並可選擇備妥 Google Gemini API Key（BYOK）。
*   **When**: 使用者在設定頁輸入 Garmin API Key（必填）、個人基本參數（性別、最大心率或年齡—輸入年齡時自動依 Tanaka 公式換算最大心率、階段訓練目標如「增重」），以及選填的 Gemini API Key（閱讀並確認免費層隱私與自由文字風險提醒），點擊「開始初始同步」。
*   **Then**:
    1.  API Key 經加密儲存於本機，不以明文留存於設定檔或日誌；若暫未填寫 Gemini API Key，Today 與 Plan 頁仍可獨立正常運作，Coach 頁顯示設定金鑰引導。
    2.  系統向 Garmin Personal API 換取暫時存取權杖，逐塊拉取近 28 天生理資料與活動摘要（每塊完成即刻落盤，不強迫補標歷史肌群）。
    3.  首頁透過本地確定性引擎即時計算出初始基準線、恢復分數與心血管 ACWR（歷史天數未滿門檻時清楚顯示暖機狀態，而非錯誤數字）。

### CUJ 2: 晨間「心理惰性 vs. 生理疲勞」判讀與未來 4 天課表動態調整

*   **Given**: 使用者已累積至少 7 天生理紀錄與近期實際運動紀錄；昨晚戴錶睡覺且手錶已同步至 Garmin Connect Mobile；使用者早晨感到提不起勁、猶豫今天是否該練。
*   **When**: 使用者開啟 App（前景同步或手動刷新），花 5 秒填寫晨間主觀檢核（1. 身體有無局部痠痛／關節不適／生病前兆與選填不適部位備註；2. 今日主觀訓練意願與精神狀態），並進入虛擬教練對話頁詢問「今天有點懶得動，我該照練還是休息？」。
*   **Then**:
    1.  若昨晚睡眠與夜間 HRV 尚未入帳，首頁頂部顯示**非阻斷式提醒橫幅**（「昨晚睡眠尚未同步」附一鍵刷新按鈕），且系統不以白天未結算靜息心率單獨計算恢復分或觸發警報；下方仍可檢視歷史數據、肌群帳本並進入教練頁，未戴錶睡覺時不阻斷其餘功能操作。
    2.  系統於本地即時算出最新客觀指標，將去識別化快照送往 Gemini。
    3.  教練回覆明確區分「心理惰性 vs. 生理疲勞」並引用客觀數據說明理由，同時產出未來 4 天（含今日）獨立建議卡片（若觸及同日使用者自行預約項目則顯示醒目調整提醒標籤）；使用者可點選該則回覆之「有幫助／無幫助」記錄實測回饋。
    4.  使用者可透過多輪對話進一步調整（例如「右膝有點緊，把明天腿換成背」，無論明天腿課表為自行預約或先前的 AI 建議，皆以單張替換建議卡處理），並在建議卡片中**逐項勾選核准**納入計畫清單，未勾選項目不寫入。

### CUJ 3: 重訓後 10 秒肌群與 RPE 重訓補標（分離計畫與實際）

*   **Given**: 使用者剛完成一場重訓並透過 Garmin 手錶同步至 Garmin Connect，且今日原訂計畫為「上肢推（胸／肩／三頭）」。
*   **When**: 使用者開啟 Rabang Vitals 並觸發前景同步。
*   **Then**:
    1.  新的重訓活動寫入實際運動紀錄；首頁僅針對「近 48 小時內且時間晚於安裝日、未標記且未略過」的重訓活動顯示輕量重訓補標卡，自動依該活動日期未取消重訓計畫預選 7 大肌群標籤選項（Chip），並預設 RPE 滑桿為 `7`。
    2.  使用者確認或微調（至少選 1 個肌群）後一鍵送出（全程 <= 10 秒），亦支援點選「略過」或由歷史活動清單進入事後補標／修改；7 天肌群帳本隨即即時更新，且日後重同步 Garmin 活動不會覆蓋已填寫的補標或略過狀態。
    3.  使用者在今日計畫卡片上手動點擊「完成」標記執行率；即使實際練的內容與原訂不同，隔日復盤一律以實際運動紀錄為準。

### CUJ 4: 使用者自訂預約運動項目、臨時取消與疲勞改期建議

*   **Given**: 使用者可於未來日期自由預約任意運動項目或休息日（不強制設定每週重複規則，例如在明天預約一筆「1 小時單車騎乘」、或某天預約「球類／長跑／休息日」）；過去 3 天實際紀錄包含一次下半身重訓與一次高強度有氧。
*   **When**: 情境 A：因天候（如下雨）或行程異動，使用者於計畫頁取消原本預約的運動項目，並點選「手動重新評估」。情境 B：預約未取消，但早晨同步後下肢疲勞與心血管負荷偏高，教練主動在建議卡片中提出「過去 3 天下肢負荷偏高，建議明日先取消或改期已預約的單車項目、改為休息或上肢訓練」。
*   **Then**:
    1.  情境 A 中，該筆預約卡片標記為已取消；點擊「手動重新評估」後跳轉至 Coach 頁並於輸入框預填固定重評提示詞待使用者確認送出，教練依更新後的空檔與恢復狀態調整後續 4 天建議。
    2.  情境 B 中，系統不得自動刪除或覆蓋使用者自行預約的項目，而是於建議卡片明確標註「建議調整已預約項目」並附上數據理由；唯有使用者主動勾選核准該建議卡片，系統才將原預約標記為已取消（若屬替換課表則同步新增一筆 AI 核准課表，保留清楚來源紀錄）。
    3.  實際執行並同步進 Garmin 的運動活動一律記入實際負荷；未來未發生的預約項目僅作為排程上下文，兩者不重複計入。

### CUJ 5: 離線、Token 過期或 Gemini 異常時的降級與本地除錯

*   **Given**: 使用者開啟 App 時處於無網路狀態，或 Garmin API Key／Gemini API Key 過期、達免費層配額上限（`429`）或回傳錯誤（`401`、`500`）。
*   **When**: 使用者嘗試同步資料或發送教練對話。
*   **Then**:
    1.  若遇 Garmin 存取權杖過期，系統自動重新換發並重試一次；若 API Key 本身失效（`401/403`），首頁顯示明確提示卡引導至設定頁更換 Key。
    2.  若離線、Gemini 達 `429` 配額上限（立即顯示配額提示、不長時卡頓重試）、逾時或 JSON 格式解析失敗，App 不崩潰、不出現空白頁，保留本地即時計算的恢復分數、警戒狀態、7 天肌群帳本與既有核准課表，並保留該次發問不重複寫入，提供手動重試按鈕。
    3.  錯誤詳情、HTTP 狀態與 Token 用量寫入本機輕量除錯事件（14 天保留期），使用者可於設定內 Debug 頁檢視並一鍵複製遮罩後除錯包（不含對話原文、個人病痛備註與原始 Garmin JSON）。

---

## Technical Plan (Architecture)

### 1. 高層架構與分層邊界

系統採精簡版 **Clean Architecture（Ports & Adapters）**，以「客觀生理計算（純 Kotlin）」與「虛擬教練推論（雲端 Gemini）」拆層，並嚴格分離 `Actual`（實際觀測）與 `Plan`（未來計畫），完全於單機 Android 執行（無後端伺服器）。

```mermaid
flowchart TD
    UI["Presentation Layer (Jetpack Compose + Material 3)"]
    VM["ViewModels (4 Screens)"]

    subgraph Repos["Application / Repository Layer"]
        VRepo["VitalsRepository (Single syncMutex, Actuals, Reactive Analytics)"]
        CRepo["CoachRepository (Plan, Chat, Atomic Adoption)"]
    end

    subgraph PureDomain["Domain: Pure Kotlin Functions (Zero Framework/DB Deps)"]
        Engine["Analytics Engine (Baselines / Recovery / TRIMP-ACWR / Muscle Ledger)"]
        DeId["ContextSnapshotBuilder (De-identification)"]
        Validator["ProposalValidator (Local Date, Schema & Lock Guard)"]
    end

    subgraph Ports["Domain Ports (Interfaces)"]
        WPort["WearableDataSource (Pure Domain SyncBatchResult)"]
        CPort["CoachService"]
    end

    subgraph Adapters["Data Layer (Adapters & Local Storage)"]
        Garmin["GarminPersonalApiDataSource (Ktor REST)"]
        Gemini["GeminiRestCoachService (Ktor REST, BYOK)"]
        RoomCore["Room SQLite: Core Tables (Actual / Plan / Coach)"]
        RoomOps["Room SQLite: Ops Tables (raw_garmin_payloads / diagnostic_events)"]
        Secrets["SecurePrefsStore (DataStore + Google Tink)"]
    end

    UI --> VM
    VM --> VRepo
    VM --> CRepo
    VRepo --> Engine
    VRepo --> WPort
    VRepo --> RoomCore
    VRepo --> Secrets
    CRepo --> Engine
    CRepo --> DeId
    CRepo --> Validator
    CRepo --> CPort
    CRepo --> RoomCore
    CRepo --> Secrets
    Garmin -.->|implements| WPort
    Gemini -.->|implements| CPort
    Garmin --> Secrets
    Garmin --> RoomOps
    Gemini --> Secrets
    Gemini --> RoomOps
```

*   **單向依賴與零快取失效**：`Engine`、`ContextSnapshotBuilder` 與 `ProposalValidator` 均為純 Kotlin 無狀態函數，不依賴 Room 或 Android 框架。由於單人 60 天觀測資料總量在數百列以內，於記憶體即時重算全套指標耗時 `< 1 ms`，系統不落盤衍生分析快取表；任何同步、重訓補標、修改個人參數或系統跨午夜（透過 `clockTickFlow`）都會透過 Room `Flow` `combine` 立即反映最新結果。
*   **純淨 Port 與明確 Ops 邊界**：`WearableDataSource` 僅回傳純 Domain 解析結果與端點錯誤摘要（不滲漏 Garmin 專屬的原始 JSON 封存細節）；原始 JSON 封存與輕量除錯事件記錄（`DiagnosticLogger`）明確歸屬為 Data Layer Adapter 對 `Ops` 表的可觀測實作細節。
*   **精簡抽象層**：MVP 以 2 個 Repository（`VitalsRepository`、`CoachRepository`）取代薄型 UseCase 樣板，維持 `UI → ViewModel → Repository (+ Pure Functions) → Room / Adapters` 最短資料流。

---

### 2. 資料流：前景同步、即時計算與交易式核准

```mermaid
sequenceDiagram
    participant U as User
    participant App as App (VM + Repositories)
    participant Pure as Pure Kotlin Domain
    participant G as Garmin Personal API
    participant DB as Room SQLite
    participant AI as Gemini REST API

    U->>App: 開啟 App (ON_RESUME 15 分鐘 Cooldown 節流) 或點擊手動刷新
    App->>G: 持有 VitalsRepository.syncMutex，於臨界區內逐塊拉取 7 類端點 JSON (含 Token 檢查與 401 重試)
    G-->>App: 封存原始 JSON 至 Ops，回傳純 Domain SyncBatchResult
    App->>DB: 逐塊以欄位級非空合併 / Upsert 寫入 Actual 表
    DB-->>App: Flow 推送最新 Actual 觀測資料
    App->>Pure: 記憶體即時計算 Baselines / Recovery / TRIMP-ACWR / Muscle Ledger (<1ms)
    App-->>U: 顯示今日客觀指標（若無昨晚睡眠與 HRV 則僅於頂部顯示非阻斷提醒橫幅）

    U->>App: 填寫晨間主觀檢核 / 發送教練提問
    App->>DB: 更新 morning_check_ins 並讀取未來 4 天計畫與當日近 12 則對話歷史 (ASC)
    App->>Pure: ContextSnapshotBuilder 組裝去識別化快照 (~1.5k tokens)
    App->>AI: POST generateContent (x-goog-api-key Header + thinkingBudget=0 + responseSchema)
    AI-->>App: { reply_zh_tw, attribution_category, suggested_items[] }
    App->>Pure: ProposalValidator 檢核日期/欄位並比對本地 USER_BOOKED 衝突
    App->>DB: 成功後於單一 Transaction 原子寫入 USER 與 ASSISTANT 列 (失敗不寫入 DB)
    App-->>U: 顯示教練回覆、G1 回饋標記與可逐項勾選建議卡片

    U->>App: 勾選特定建議項目點擊「納入計畫」
    App->>DB: 單一 Transaction 內二次驗證並依 action_type (ADD/REPLACE/CANCEL) 原子更新 planned_sessions 與採納狀態
```

---

### 3. 本地資料模型（Room SQLite 8 張表與 `SecurePrefsStore`）

核心資料表收斂為 **8 張表**，嚴格切分為 **Actual（實際觀測）**、**Plan（未來計畫）**、**Coach（對話與建議）** 與 **Ops（封存與除錯）** 四個群組；所有日期欄位一律採裝置本地時區（`ZoneId.systemDefault()`／Garmin `calendarDate`）之 ISO 字串 `YYYY-MM-DD`，**全系統時間戳記一律統一採用 Epoch Seconds（`_epoch_sec`）**。完整 Kotlin 欄位型別、Room 註解與 Enum 常數單一收斂於 Detailed Implementation Plan §3–§4。

| 群組 | 資料表 | 職責、主鍵與核心寫入不變量 |
| :--- | :--- | :--- |
| **Actual** | `daily_biometrics` | 主鍵 `date`；儲存夜間 HRV、RHR、睡眠分數／時長、Body Battery、體重與體脂。**寫入不變量**：因由多端點共同填入，強制採欄位級非空合併更新，禁止整列取代以免將他端點欄位覆寫為空值 |
| **Actual** | `actual_activities` | 主鍵 `garmin_activity_id`；儲存運動時間、類別、時長、心率、卡路里與距離（不存活動標題、GPS 或衍生快取）。**寫入不變量**：採原地 Upsert 更新，禁止先刪後插 |
| **Actual** | `activity_strength_tags` | 1:1 對應 `actual_activities`（外鍵禁用級聯刪除）；儲存 7 大重訓肌群集合、RPE 與略過旗標，確保 Garmin 重同步不會覆蓋或刪除手動補標 |
| **Actual** | `morning_check_ins` | 主鍵 `date`；儲存晨間不適等級、選填不適部位備註（上限 100 字元）與訓練意願，同日可覆寫更新 |
| **Plan** | `planned_sessions` | 自增整數主鍵 `id`；儲存未來計畫標題、類別、目標肌群、時長、強度、來源（`USER_BOOKED` / `AI_ADOPTED`）與狀態（`PLANNED` / `COMPLETED` / `CANCELLED`） |
| **Coach** | `coach_messages` | 自增整數主鍵 `id`、依 `thread_date` 索引切分單日對話；儲存訊息文本、`attribution_category`、`helpfulness_rating`、內嵌建議清單 JSON（含本地 `itemId` 與單項 `PENDING` / `ADOPTED` 狀態）與 Token 統計；`context_snapshot_json` 僅存於 `ASSISTANT` 單側 |
| **Ops** | `raw_garmin_payloads` | 複合鍵 `(endpoint, date_range_key)`；本機沙盒封存近 60 天原始 Garmin JSON 供開發排錯（約 2–5 MB，定期自動清理） |
| **Ops** | `diagnostic_events` | 自增主鍵 `id`；記錄 Garmin 同步與 Gemini 請求之狀態碼、延遲、輕量摘要與可選 `coach_message_id` 參照（不重複存快照；於啟動與同步後清理 14 天前紀錄） |

**`SecurePrefsStore`（加密金鑰與個人偏好）**：
*   採 **Google Tink（AES256-GCM AEAD）＋ Jetpack DataStore Preferences** 單一門面管理：加密保存 `garmin_api_key`、`garmin_bearer_token`、`garmin_token_expires_epoch_sec`、`gemini_api_key`；同時管理個人偏好 `sex`、`hr_max_bpm`、`training_goal_phase`、`training_goal_note`（上限 100 字元）、`gemini_free_tier_ack`、`app_install_epoch_sec` 與 `last_auto_sync_epoch_sec`。

---

### 4. Garmin Connect Personal API 同步設計

*   **認證與 7 類端點契約**：
    *   透過官方 Personal API 個人金鑰換發 24 小時 Bearer Token，快取效期並於滿 23 小時前主動換發；資料請求遇 `401` 時於當前同步臨界區內直接重新換發並重試一次，若換發端點本身回 `401/403` 則於首頁顯示更換 API Key 提示卡。
    *   MVP 僅呼叫 7 類純 JSON 摘要端點（不使用 `.FIT` 下載）：`hrv`、`sleep`、`dailyHeartRate`、`bodyBattery`、`usersummary`、`weight` 與 `activitylist`。所有端點確切欄位、`rhr_bpm` 來源與分頁參數由 **Day-0 Live Probe（OQ1）** 實測確認後鎖定。
*   **回填、增量同步、單一並發鎖與防錯策略**：
    *   **單一 `syncMutex` 與跨頁協程生命週期**：僅由 `VitalsRepository` 持有單一 `syncMutex` 串行化所有 Garmin 同步作業，並於 `AppContainer.applicationScope` 執行（防止使用者切換頁面中斷 28 天回填）；`GarminPersonalApiDataSource` 內之 Token 檢查與 `401` 重試皆直接執行於此同步臨界區內，**不再額外配置第二把鎖，亦不重入 `syncMutex`**。
    *   **逐塊落盤 28 天回填**：由 `VitalsRepository` 將 28 天切為 4 個 7 天區間循序呼叫 `WearableDataSource.fetchSyncBatch`，**每完成 1 塊即刻寫入 `Actual` 表**，防止中途斷網浪費前段抓取結果；`activitylist` 採分頁查詢（例如 `limit = 20`）或 7 天分塊拉取，任一端點遇空主體 `HTTP 500` 時，於單分塊內自動對半切分（最小至 1 天）重試。
    *   **逾時、限流與部分失敗**：Garmin 請求於 Ktor OkHttp 同時設定 `connectTimeoutMillis`、`socketTimeoutMillis` 與 `requestTimeoutMillis` 為 `15 秒`；遇 `HTTP 429` 優先尊重 `Retry-After` Header，否則採指數退避（`1s → 2s → 4s`，最多 3 次）。多端點同步採**單端點部分提交**（成功端點即刻落盤，失敗端點記錄至 `diagnostic_events` 並於 UI 提示）。
    *   **前景節流與非阻斷睡眠提示**：於 `MainActivity` `ON_RESUME` 檢查已設定 Garmin Key 且距上次自動同步超過 **15 分鐘 Cooldown** 時觸發增量同步（拉取近 2 天），手動刷新略過冷卻。當今日 `sleep_score == null && hrv_nightly_ms == null` 時，首頁頂部顯示非阻斷提醒橫幅。

---

### 5. 純 Kotlin 確定性生理演算法引擎

所有計算位於 `domain/analytics/`，零框架依賴、100% 公開公式與單元測試覆蓋，所有純函數顯式接受 `today: LocalDate` 與 `nowEpochSec: Long` 參數，並遵守 **Actual 不依賴 Plan** 與 **心血管負荷／重訓負荷正交分離** 原則：

1.  **`BaselineCalculator`（MAD-Winsorized 滾動基準線）**
    *   **輸入值域校驗**：運算前過濾非法值——`hrv_nightly_ms > 0.0`（否則視為 `null`，避免 `ln(0)` 產生 `-Infinity`）、`rhr_bpm in 30..120`、`sleep_score in 0..100`。
    *   **窗口與公式**：取本地日曆日 `[D-60..D-1]`（無數據洩漏，初期由 28 天回填起步，隨日常同步累積至 60 天）之有效歷史值 $X = \{x_1, \dots, x_n\}$。當 `daysUsed == 0` 時，`median`、`mad`、`sigma`、`winsorizedMean`、`zScore` 均回傳 `null`。
        *   中位數 $M = \text{median}(X)$（偶數筆取中間兩數平均），$\text{MAD} = \text{median}(|x_i - M|)$。
        *   **`MAD == 0` 防護**：$\sigma = \max(1.4826 \times \text{MAD},\ \sigma_{\min})$（預設 $\sigma_{\min}$：`ln(HRV) = 0.05`、`RHR = 1.0 bpm`、`SleepScore = 3.0`）。
        *   **Winsorize 基準中心與 z-score**：令 $x_i' = \text{clamp}(x_i,\ M - 3\sigma,\ M + 3\sigma)$，基準中心採 Winsorized 算術平均數 $\mu_w = \text{mean}(x_i')$，當日標準分數為 $z = \text{clamp}\big(\frac{x_{\text{today}} - \mu_w}{\sigma},\ -3.0,\ +3.0\big)$。
    *   **暖機規則**：歷史有效筆數 `daysUsed < 7` 時，標記 `isWarmingUp = true` 且 `zScore = null`（不參與恢復分加權與異常標記）。
2.  **`RecoveryScoreCalculator`（可解釋每日恢復分數 `0..100`）**
    *   **狀態優先序與未結算 RHR 防護**：
        1.  若當日 `sleep_score == null && hrv_nightly_ms == null`：直接回傳 `recoveryStatus = INSUFFICIENT_DATA`、`recoveryScore = null`、`alertFlag = NORMAL`（禁止以白天未結算 RHR 單獨計分或觸發警報）。
        2.  否則僅納入當日具合法值且 `zScore != null` 之指標計算 `availableMetricsCount (0..3)`：若 `availableMetricsCount > 0`，`recoveryStatus = READY`。
        3.  若 `availableMetricsCount == 0` 且三指標皆處於 `isWarmingUp == true`：`recoveryStatus = WARMING_UP`。
        4.  其餘情境：`recoveryStatus = INSUFFICIENT_DATA`。
    *   **權重與截斷線性映射**：基礎權重為 `ln(HRV)` `0.45`（正向）、`RHR` `0.30`（反向，即 $-z_{\text{RHR}}$）、`Sleep Score` `0.25`（正向）；缺值時依剩餘指標按原比例動態重分配權重。單項分數採截斷線性映射 $\text{subScore} = \text{clamp}(70.0 + 15.0 \times z_{\text{dir}},\ 0.0,\ 100.0)$（基準 $z=0 \to 70$、$+2\sigma \to 100$、$-2\sigma \to 40$），加權總和四捨五入為 `recoveryScore: Int?`（`roundToInt()`）。
    *   **單向負面異常標記**（僅看 `ln(HRV)` 與 `RHR`，`Sleep Score` 不觸發警報）：
        *   `ALERT`：`z_lnHRV <= -1.5 || z_RHR >= +1.5`
        *   `WATCH`：`z_lnHRV <= -1.0 || z_RHR >= +1.0`
        *   `NORMAL`：其餘情境（含兩者皆無可用 z-score 時）。
3.  **`CardioLoadAcwrCalculator`（純心血管負荷：Banister TRIMP ＋ EWMA-ACWR）**
    *   **嚴格正交分離**：排除 `category == STRENGTH` 活動（避免重訓光學心率雜訊污染心血管趨勢，且不混入 Foster sRPE）。僅對非 `STRENGTH` 且具合法 `avgHr` 的實際活動計算 Banister 指數型 TRIMP（Banister, 1991）：
        $$\text{TRIMP} = D \times \Delta\text{HR}_r \times 0.64 \times e^{b \cdot \Delta\text{HR}_r},\quad \Delta\text{HR}_r = \text{clamp}\left(\frac{\text{HR}_{\text{avg}} - \text{HR}_{\text{rest}}}{\text{HR}_{\max} - \text{HR}_{\text{rest}}},\ 0,\ 1\right)$$
        其中性別係數 $b = 1.92$（男）/ $1.67$（女）；$\text{HR}_{\text{rest}}$ 取 `[D-60..D-1]` 滾動基準中位數 RHR（有效天數 `< 7` 時採常數 `60 bpm`）；若 `hrMaxBpm == null || hrMaxBpm <= hrRest` 回傳 `TRIMP = 0.0`。
    *   **每日序列與 EWMA-ACWR**（Williams et al., 2017）：`seriesStartDate = max(earliestBiometricOrActivityDate, today.minusDays(59))`，自 `seriesStartDate` 至 `today` 逐日建表，同日多筆符合活動加總為 $L_t$，無活動日補 `0.0`。精確係數 $\lambda_a = 2.0 / 8.0 = 0.25$、$\lambda_c = 2.0 / 29.0$。**冷啟動初值**：以序列首 7 日平均初始化 $\text{EWMA}_{a,0} = \text{EWMA}_{c,0} = \text{mean}(L_0 \dots L_{\min(6, N-1)})$，遞迴自 $t = 1$ 起算至 $N - 1$。
    *   **啟用門檻**：須累積 `>= 14` 個日曆天歷程（`N >= 14`）且 `ewma_chronic >= 15.0` 才輸出 `acwr: Double?`（`acwrStatus = READY`），否則回傳 `null`（`acwrStatus = COLD_START`）。
4.  **`MuscleFatigueLedgerCalculator`（7 大重訓肌群帳本 ＋ 7 天有氧摘要）**
    *   **單一肌群枚舉與活動映射**：`MuscleGroup` 固定為 7 大重訓肌群（`QUADS_GLUTES`、`HAMSTRINGS_CALVES`、`CHEST`、`BACK`、`SHOULDERS`、`ARMS`、`CORE`）。Garmin `activity_type` 映射規則（Day-0 驗證微調）：`strength_training` / `fitness_equipment` → `STRENGTH`；含 `cycling` / `biking` → `CYCLING`；含 `running` → `RUNNING`；其餘 → `OTHER`。
    *   **滾動 168 小時視窗與時鐘微偏保護**：讀取結束時間滿足 `endEpochSec >= nowEpochSec - 168L * 3600L` 之實際活動（不設嚴格上界以免手錶時鐘微快時漏算剛完成活動）。`hoursSinceLastTrained = max(0.0, (nowEpochSec - endEpochSec) / 3600.0)`；168 小時內 0 次回傳 `null`。
    *   **肌群暴露負荷、有氧獨立摘要與未補標可見度**：
        *   已補標重訓：每個標記肌群各自累計完整場次 Foster sRPE（`exposedSrpe7d += durationMin * rpe`；若 `rpe == null` 則僅計入次數與時間、跳過 sRPE 累加）。
        *   有氧活動（`CYCLING`、`RUNNING`、`OTHER`）：獨立彙整至 `CardioSummary7d`（`totalSessions7d`、`hoursSinceLastCardio`、`lowerBodyCardioSessions7d`、`hoursSinceLastLowerBodyCardio`，其中下肢有氧僅計 `category in setOf(CYCLING, RUNNING)`）。
        *   **未補標重訓可見度**：凡近 168 小時內之 `STRENGTH` 活動滿足 `tag == null || tag.muscleGroups.isEmpty()`（涵蓋未標記與略過者），皆列入 `untaggedStrengthSessions7d`（元素為 `UntaggedStrengthSession(date, durationMin)`）。
5.  **體重 7 天變化（`weight_delta_7d_kg`）**：取 `[today - 2 .. today]` 最新有效體重，減去 `[today - 9 .. today - 6]` 中最接近 `today - 7` 的有效體重；任一區間無有效值回傳 `null`。

---

### 6. 去識別化管線與 Gemini REST 虛擬教練契約

*   **`ContextSnapshotBuilder`（結構化去識別化快照）**：
    *   送往 Gemini 的 JSON 快照排除姓名、Garmin ID、活動自訂名稱與 GPS 座標，保留客觀生理證據（含 `recovery_status` 與 `acwr_status` 旗標）、體重／體脂與 `weight_delta_7d_kg`、`sleep_duration_min`、`body_battery_high`、7 大肌群帳本與 `cardio_summary_7d`、晨間主觀檢核（當日未填時輸出 `null`）、階段目標與未來 4 天 `planned_sessions_4d`（僅含 `PLANNED` 與 `COMPLETED`、排除 `CANCELLED`，帶完整 `target_muscles`、`planned_duration_min` 與 `planned_intensity`）。單次快照約 **1,200–2,000 tokens**，精簡結構範例如下：

```json
{
  "today": "2026-12-24",
  "day_of_week": "THURSDAY",
  "goal": { "phase": "BULKING", "note": "增重為主，維持下肢力量" },
  "biometrics_today": {
    "recovery_status": "READY",
    "recovery_score": 76,
    "available_metrics_count": 3,
    "alert_flag": "NORMAL",
    "ln_hrv_z": 0.35,
    "rhr_z": -0.10,
    "sleep_z": 0.20,
    "sleep_duration_min": 445,
    "body_battery_high": 84,
    "weight_kg": 71.4,
    "weight_delta_7d_kg": 0.2,
    "body_fat_pct": 16.8
  },
  "cardio_load": { "acwr_status": "READY", "ewma_acute": 58.2, "ewma_chronic": 52.0, "acwr": 1.12 },
  "fatigue_ledger_7d": {
    "muscle_groups": [{ "group": "QUADS_GLUTES", "hours_since_last_trained": 26.5, "sessions_7d": 2, "exposed_srpe_7d": 760 }],
    "cardio_summary_7d": {
      "total_sessions_7d": 3,
      "hours_since_last_cardio": 14.0,
      "lower_body_cardio_sessions_7d": 3,
      "hours_since_last_lower_body_cardio": 14.0
    },
    "untagged_strength_sessions_7d": [{ "date": "2026-12-21", "duration_min": 45 }]
  },
  "morning_check_in": {
    "pain_or_illness_level": "NONE",
    "pain_location_note": null,
    "motivation_state": "LOW_LAZY"
  },
  "planned_sessions_4d": [
    {
      "id": 12,
      "date": "2026-12-25",
      "title": "單車 60 分鐘",
      "category": "CARDIO",
      "target_muscles": [],
      "planned_duration_min": 60,
      "planned_intensity": "Zone 2",
      "source": "USER_BOOKED",
      "status": "PLANNED"
    }
  ]
}
```

*   **`GeminiRestCoachService`（直接 REST API 與 OpenAPI 3.0 契約）**：
    *   MVP 鎖定模型常數 **`gemini-2.5-flash`**；API Key **強制透過 HTTP Header `x-goog-api-key` 傳遞**（禁用 URL `?key=`），於 Ktor OkHttp 同時設定 `connectTimeoutMillis`、`socketTimeoutMillis` 與 `requestTimeoutMillis` 為 `45 秒`。
    *   **輸出防截斷與 OpenAPI 3.0 Schema 規則**：`generationConfig` 明確設定 `responseMimeType = "application/json"`、`responseSchema`、`temperature = 0.3`、`maxOutputTokens = 2048` 與巢狀 `thinkingConfig = { "thinkingBudget": 0 }`。`responseSchema` 嚴格遵守 Gemini OpenAPI 3.0 子集（可空欄位使用 `"nullable": true`，禁用 `anyOf`、`type: ["integer", "null"]` 與 `additionalProperties`）；回應解析前強制檢查 `finishReason == "STOP"`，並擷取 `usageMetadata.promptTokenCount`／`candidatesTokenCount`。
    *   **對話歷史與原子寫入**：`systemInstruction` 注入繁體中文角色規範、狀態旗標解讀約束與最新快照；歷史訊息以 `ORDER BY created_at_epoch_sec DESC LIMIT 12` 取出當日最近 **12 則訊息（6 組一問一答）** 後反轉為時間正序（`ASC`），將 `USER → "user"`、`ASSISTANT → "model"`，且歷史 `model` 訊息僅附精簡文本與 `[已採納：...]` 摘要（不含舊快照）。僅於 Gemini 成功並通過驗證後，於單一資料庫交易原子寫入 `USER` 與 `ASSISTANT` 兩列（失敗時不寫入 DB，由 `CoachViewModel` 保留輸入供重試）；遇 `429` 立即提示配額上限。
    *   合法回應實例：

```json
{
  "reply_zh_tw": "你的 ln(HRV) 為基準線 +0.35σ、RHR 正常且胸肩已休 72 小時，今天低意願偏向心理惰性；但下肢 26.5 小時前練過且明日有預約單車，今天建議改練上肢推。",
  "attribution_category": "LIKELY_MENTAL_FRICTION",
  "suggested_items": [
    {
      "action_type": "ADD",
      "target_plan_id": null,
      "date": "2026-12-24",
      "title": "上肢推（胸／肩）中等容量",
      "category": "STRENGTH",
      "target_muscles": ["CHEST", "SHOULDERS", "ARMS"],
      "planned_duration_min": 50,
      "planned_intensity": "RPE 7-8",
      "rationale": "下肢昨日已完成深蹲且明日有預約單車，今日安排上肢推不衝突"
    }
  ]
}
```

    *   **正交契約枚舉與核准交易規則（單一外鍵 `target_plan_id` + 本地 `itemId`）**：
        *   `attribution_category`：`LIKELY_MENTAL_FRICTION | LOCAL_MUSCLE_FATIGUE | SYSTEMIC_FATIGUE | READY_TO_TRAIN`
        *   `action_type`（同時適用 `USER_BOOKED` 與 `AI_ADOPTED`，僅使用單一外鍵 `target_plan_id: Long?`）：
            *   `ADD`（`target_plan_id = null`）：新增一筆 `AI_ADOPTED` 計畫。
            *   `REPLACE`（`target_plan_id != null`）：於單一交易內將既有 `target_plan_id` 標記為 `CANCELLED`，並新增一筆新的 `AI_ADOPTED` 計畫。
            *   `CANCEL`（`target_plan_id != null`）：將既有 `target_plan_id` 標記為 `CANCELLED`。
        *   `category`：`STRENGTH | CARDIO | REST | OTHER`（`REST` 允許 `planned_duration_min = 0` 或 `null`，其餘類別須 `> 0`）。
        *   **`ProposalValidator` 兩階段檢核（解析時＋採納交易內）**：解析回應時為每筆合法提案賦予本地 UUID `itemId`，並過濾超出 `[today .. today + 3]` 日期、空白標題、無效枚舉、非 `REST` 零時長，以及 `ADD` 帶非空 `targetPlanId` 或 `REPLACE`/`CANCEL` 缺 `targetPlanId` 之非法項。若 `REPLACE`/`CANCEL` 之 `targetPlanId` 指向既有 `USER_BOOKED && PLANNED` 行程，或 `ADD` 提案與同日既有 `USER_BOOKED && PLANNED` 行程並存，皆標記 `touchesUserBooked = true`。點擊「納入選取項目」時，於 `database.withTransaction` 內驗證每筆選取項之 `item.status == PENDING`、無同批重複鎖定同一 `targetPlanId` 且目標列仍為 `PLANNED`；任一驗證失敗採**整批原子回滾**並提示重新評估，全部通過則完成寫入並將對應 `itemId` 狀態更新為 `ADOPTED`。

---

### 7. Presentation Layer（4 畫面精簡 UI）

以 Jetpack Compose + Material 3 建構深炭黑底色主視覺，採輕量 `enum AppTab`＋`Scaffold(bottomBar)` 切換 4 頁（無須引入 `navigation-compose`）：

1.  **Today（今日總覽）**：非阻斷式頂部同步／睡眠提醒橫幅、恢復分數與客觀指標展開卡（`ln(HRV)` / `RHR` / `Sleep Score` / 睡眠時長 / Body Battery / 體重與體脂 / 心血管 ACWR / `alert_flag` / 7 天肌群帳本與有氧摘要）、晨間主觀檢核卡（同日可修改）、近 48 小時未標記重訓補標卡（7 大肌群 Chip＋RPE 滑桿＋略過鈕，另附 `ModalBottomSheet` 近 14 天重訓歷史補標入口）、今日計畫卡片（一鍵點擊完成）。
2.  **Plan（未來 4 天計畫與預約）**：顯示今日起 4 天（`D0..D3`）`planned_sessions` 時間軸，區分「自行預約」與「AI 核准」標籤；提供「＋ 預約運動／休息日」、單筆取消或點擊完成，以及「手動重新評估」按鈕（跳轉至 Coach 頁並於輸入框預填固定重評提示詞待送出）。
3.  **Coach（虛擬教練對話）**：當日多輪對話介面（未設定 Gemini Key 時顯示設定引導；已設定時提供一鍵發起「心理惰性 vs. 生理疲勞」評估按鈕）；每則 AI 回覆附 G1「有幫助／無幫助」回饋鈕與可**逐項勾選核准**的建議卡片（觸及 `USER_BOOKED` 顯示橘色調整提醒標籤），點擊「納入選取項目」即執行交易寫入。
4.  **Settings & Debug（設定與除錯）**：Garmin 與 Gemini API Key 管理（含完整免費層隱私聲明）、個人生理參數（性別、`HR_max` 或年齡自動換算、階段目標與備註）、「開始 28 天回填」按鈕，以及 14 天 `diagnostic_events` 檢視與複製遮罩後除錯包按鈕。

---

## Alternatives Considered

### Alternative A: 以 Pixel 地端 Gemini Nano（ML Kit GenAI / AICore）作為 MVP 主力 AI 引擎

*   **Pros**: 生理與訓練資料不離開手機，零 API 費用，可離線推論。
*   **Cons**: 地端小模型上下文視窗小，多約束條件（近 7 天肌群＋ACWR＋預約項目＋階段目標）的 4 天連貫排課與多輪對話能力不足，繁體中文搭配嚴格 JSON Schema 的輸出穩定度偏低，且綁定特定 Pixel 機型與 AICore 除錯成本。
*   **Reason for Rejection**: MVP 核心驗證目標在於教練判讀與 4 天動態排課的參考價值，地端模型品質風險會直接干擾驗證；改採雲端 Gemini BYOK＋結構化去識別化，透過 `CoachService` 保留未來擴充空間。

### Alternative B: 引入 Garmin FIT SDK 下載並解析二進位 `.FIT` 檔

*   **Pros**: 可取得逐秒心率（提升高強度間歇訓練 TRIMP 精準度）以及使用者於 Garmin Connect 手動編輯後的重訓動作組數。
*   **Cons**: 需引入 Java FIT SDK 依賴並為每筆活動執行二進位下載與解壓；且手錶自動動作辨識常產生 Unknown 或誤判，未經逐組手動修正前會干擾肌群負荷統計。
*   **Reason for Rejection**: 在 14 天實測期內，10 秒手動補標搭配 JSON 摘要的資料可用度與開發效率更高；FIT SDK 留待後續階段評估。

### Alternative C: 純規則模板引擎（不使用 LLM）或以硬規則歸因矩陣錨定 LLM

*   **Pros**: 零 API 成本、零幻覺風險、100% 離線與確定性輸出。
*   **Cons**: 無法處理多輪自然語言微調（例如臨時反應右膝不適、調整後續行程）；若另建未驗證的硬規則矩陣判定「心理惰性 vs. 生理疲勞」並強制錨定 LLM，會破壞 Actual／Plan 分離並在邊界情境鎖死 LLM 推論。
*   **Reason for Rejection**: 最終採清晰分工：純 Kotlin 只算 100% 公開公式的客觀指標，雲端 Gemini 綜合客觀證據、晨間主觀檢核與未來計畫進行語意歸因與多輪調整。

### Alternative D: 對話自動覆寫計畫表（Auto-Apply）或合併 Plan／Actual 為單一資料表

*   **Pros**: 使用者少一次勾選確認；資料表數量更少。
*   **Cons**: 若 LLM 誤解語意或產生幻覺，會未經確認即覆寫或刪除使用者預約的運動與休息日；將未來預定運動與 Garmin 實際同步活動混在同表會造成負荷重複計算，過期提案亦會覆蓋同日期間的手動修改。
*   **Reason for Rejection**: 嚴格分離 `Plan` 與 `Actual` 並採單次勾選確認的交易寫入，避免負荷重複計算與誤覆蓋風險。

### Alternative E: 在 MVP 納入飲食追蹤（MFP 匯入／AI 餐食拍照）與進階生理模組（睡眠債、時差保護、手錶同步）

*   **Pros**: 增重期可一併監控熱量與蛋白質缺口，健康監控面向更廣。
*   **Cons**: MyFitnessPal CSV 匯出需付費訂閱且須手動匯出匯入檔案；影像辨識與飲食資料庫屬獨立子系統，連同睡眠債、跨時區保護與 Connect IQ 通訊會將 MVP 開發期程由 1–2 週拉長至 4–6 週，延遲核心假設驗證。
*   **Reason for Rejection**: 違反 MVP 於 1–2 週內交付 14 天實測的目標，全部移入後續階段（Future Improvements）。

### Alternative F: 使用 `androidx.security:security-crypto` 與獨立版 Android Gemini SDK / Firebase AI Logic

*   **Pros**: 舊版網路教學範例多。
*   **Cons**: `security-crypto` 與獨立版 `com.google.ai.client.generativeai` 均已被 Google 官方棄用；Firebase AI Logic 需建立 Firebase 專案並引入 Google Services 依賴，對無後端單人 BYOK App 屬多餘負擔。
*   **Reason for Rejection**: 採用官方維護中的 Jetpack DataStore Preferences + Google Tink 管理金鑰，並以 Ktor Client 直接呼叫 Gemini REST API，零 Firebase 依賴且可精準控制請求參數與事件記錄。

---

## Risks & Mitigations

| 風險類別 | 具體限制與失敗模式 | 緩解策略（Mitigation） |
| :--- | :--- | :--- |
| **Garmin API 契約與限流** | 單次回應超 256 KB 觸發空主體 `HTTP 500`、31 天上限、動態 `429` 限流、不同錶款欄位差異（OQ1）。 | 實作前強制執行 Day-0 Live Probe 存下真實 Fixture；`VitalsRepository` 切分 4 × 7 天逐塊落盤、活動採分頁／分塊；遇空主體 `500` 自動對半縮小窗口重試；前景自動同步加 15 分鐘 Cooldown 與單一 `syncMutex` 串行化（Token 換發直接於臨界區內執行，避免重入死鎖）。 |
| **Gemini 輸出截斷與配額** | `gemini-2.5-flash` 預設思考模式消耗大量 output tokens 造成 JSON 截斷（`MAX_TOKENS`）與延遲暴增；Free Tier 每日 RPD 易耗盡回 `429`。 | 鎖定模型常數 `gemini-2.5-flash`，設定 `thinkingBudget = 0`、`maxOutputTokens = 2048`、`temperature = 0.3`、OpenAPI 3.0 `"nullable": true` 並驗證 `finishReason == "STOP"`；`429` 立即提示配額上限不長時退避；離線或失敗時保留本地客觀指標與既有計畫可用。 |
| **隱私外洩與 Auto Backup** | 本地 `raw_garmin_payloads` 含 Garmin 原始 GPS／標題；Android Auto Backup 與 Android 12+ D2D 傳輸會備份 Room DB 與 Tink Keyset 造成外洩與 `AEADBadTagException`；快照含自由文字欄位。 | 強制 `android:allowBackup="false"`、`android:fullBackupContent="false"` 並於 `data_extraction_rules.xml` 之 `<cloud-backup>` 與 `<device-transfer>` 同時排除 `database`、`sharedpref` 與 `file`；禁用 `ktor-client-logging`；設定頁明文涵蓋所有自由文字欄位風險；Debug 除錯包徹底排除對話原文、病痛備註與原始 JSON。 |
| **演算法冷啟動與失真** | 未戴錶日白天未結算 RHR 觸發假 `ALERT`；EWMA 零初始化造成 14 天實測期 ACWR 虛高 30–50%；整數 RHR `MAD == 0` 除零；跨午夜 `Flow` 未重算；首週未補標或略過重訓被 AI 誤當無疲勞。 | 無睡眠且無 HRV 時停用單獨 RHR 算分；EWMA 以首 7 日平均初始化並排除重訓心率雜訊；強制 `sigma >= minDispersionFloor` 與值域校驗；加入 `clockTickFlow` 驅動跨午夜重算；帳本以 `tag == null \|\| muscleGroups.isEmpty()` 列出 `untagged_strength_sessions_7d`。 |
| **單機無雲端備份限制** | 單人無後端架構下，解除安裝 App 或更換手機將遺失手動補標、預約課表與對話歷史。 | MVP 兩週實測期明確接受此限制（Garmin 28 天生理與活動可隨時重新回填）；後續版本視實測留存需求再評估本地加密 JSON 匯出／匯入。 |

---

## Non-Functional Requirements

*   **Security & Privacy**:
    *   Garmin Personal API Key、24 小時 Bearer Token 與 Gemini BYOK API Key 一律透過 **Google Tink（AES256-GCM AEAD）＋ Jetpack DataStore Preferences** 加密儲存，嚴禁明文寫入 SharedPreferences、Room 或 Logcat；嚴禁安裝 `ktor-client-logging`。
    *   強制設定 `android:allowBackup="false"`、`android:fullBackupContent="false"`，並於 `data_extraction_rules.xml` 的 `<cloud-backup>` 與 `<device-transfer>` 同時排除 Room 資料庫（`rabang_vitals.db`）、Tink Keyset（`rabang_tink_keyset_prefs.xml`）與 DataStore（`datastore/`）。
    *   Gemini API Key **強制透過 HTTP Header `x-goog-api-key` 傳遞**，嚴禁寫入 URL 查詢參數。
    *   明確區分資料邊界：`raw_garmin_payloads` 僅存於本機應用沙盒（60 天滾動保留，永不上傳雲端）；外送至 Gemini 的 `ContextSnapshot` 經 `ContextSnapshotBuilder` 結構化去識別化（不含姓名、Garmin ID、活動自訂標題與 GPS 座標）。
    *   設定頁明確揭露 Google AI Studio 免費層條款風險（輸入可能用於產品改善），並提醒使用免費層時避免於**對話文字、晨間不適備註（`pain_location_note`）、自訂預約標題（`planned_sessions.title`）與階段目標備註**中輸入可識別個人身分或私密醫療資訊；建議優先使用付費層 Key。
    *   Debug 頁「複製遮罩後除錯包」**嚴格排除** `coach_messages.content_text`、`pain_location_note` 與 `raw_garmin_payloads`，僅匯出 App 版本／系統資訊與經正則遮罩（`ApiKey`、`Bearer`、`x-goog-api-key`）的 `diagnostic_events` 摘要。
*   **Performance, Quota & Token Budget**:
    *   前景日常增量同步（近 2 天）＋記憶體即時計算全套生理指標（`< 1 ms`）端對端耗時目標 **<= 15 秒**；前景自動同步受 15 分鐘冷卻節流，手動刷新不受限。
    *   首次 28 天回填由 `VitalsRepository` 切分 4 個 7 天分塊循序拉取並逐塊落盤（實際安全分塊天數待 OQ1 實測確認），遇空主體 `HTTP 500` 自動二分縮小窗口重試；Garmin 逾時 `15 秒`（connect/socket/request 一致）、遇 `429` 尊重 `Retry-After` 或執行 `1s → 2s → 4s` 退避（最多 3 次）。
    *   Gemini 請求固定使用 `gemini-2.5-flash`，設定 `45 秒` 逾時（connect/socket/request 一致）、`thinkingBudget = 0`、`maxOutputTokens = 2048`、`temperature = 0.3`；單輪輸入控制在約 **1,200–2,000 tokens 快照＋當日最近 12 則訊息（6 組一問一答，不含舊快照）**。計入繁體中文分詞（約 1–1.5 tokens／字），單人每日預估消耗約 **25k–50k input tokens 與 6k–10k output tokens**（Paid Tier 約 USD 0.03–0.08／天）。
    *   本地儲存：`raw_garmin_payloads` 保留近 60 天滾動清理（預估佔用 2–5 MB）；`diagnostic_events` 僅存輕量事件摘要並於 App 背景啟動與每次同步完成後清理 14 天前紀錄。
*   **Reliability, Degradation & Replayability**:
    *   網路中斷、Garmin API 錯誤或 Gemini 逾時／`429`／JSON 解析失敗時，首頁與計畫頁須維持核心離線檢視與本地編輯可用（即時顯示最新本地客觀指標與既有核准課表），不得出現空白頁或閃退。
    *   衍生指標採讀取時記憶體即時計算，調整公式或個人參數立即生效，無快取遷移或重算按鈕需求；`raw_garmin_payloads` 保留供開發排錯與離線單元測試檢視。

---

## Additional Resources

*   前置腦力激盪 RFC：[rabang-vitals-mvp.md](./rabang-vitals-mvp.md)
*   原始專案構想備忘：[plan.md](../../plan.md)
*   [Garmin Connect Personal API 官方文件](https://developer.garmin.com/gc-developer-program/personal/personal-api/)（Swagger：`personal.connectapi.garmin.com`）
*   公開運動生理學與統計公式來源：
    *   Banister, E. W. (1991). *Modeling elite athletic performance*（指數型 TRIMP）
    *   Foster, C. et al. (2001). *A new approach to monitoring exercise training*（Session RPE）
    *   Williams, S. et al. (2017). *Better way to determine the acute:chronic workload ratio?*（EWMA-ACWR）
    *   Tanaka, H. et al. (2001). *Age-predicted maximal heart rate revisited*（`208 - 0.7 * age`）

---

## Future Improvements

*   **地端小模型混合架構（v0.2+）**：保留 `CoachService` 介面，待實測驗證雲端教練價值後，再評估將離線短摘要或重訓標籤推斷交給 Pixel Gemini Nano。
*   **進階生理模組與趨勢圖表（v0.2+）**：補上睡眠債與就寢推算（`SleepNeedCalculator`）、Today vs. 7D vs. 30D 趨勢圖、SpO₂／呼吸頻率異常偵測、跨時區保護（Jet-Lag Guard）與 WorkManager 晨間背景同步。
*   **可選 `.FIT` 解析、穿戴擴充與備份（v0.3+）**：視需求引入 FIT SDK 支援逐秒心率 TRIMP；實作 Health Connect / Oura / Apple Health Adapter、Garmin Connect IQ 手錶端摘要推送（`WatchSyncBridge`），以及本地加密 JSON 備份匯出／匯入。
*   **飲食與增重熱量連動（v0.3+）**：待核心訓練排課驗證成功後，視需求新增輕量每日熱量／蛋白質目標或 Health Connect 營養資料串接。

---

## Detailed Implementation Plan

本實作計畫採**單一模組 Android App**（Package Root：`com.rabang.vitals`、`minSdk = 28`、`compileSdk = 35`、`targetSdk = 35`）搭配**手動建構子相依注入（`AppContainer`）**與 **2 個精簡 Repository**，按 **5 個可獨立編譯與驗證的漸進階段（Phase 0 → Phase 4）** 推進。所有程式碼檔案以 repo root 為基準列出完整路徑；全系統時間戳記一律統一為 **Epoch Seconds（`_epoch_sec`）**。

### Target Files by Incremental Phase

---

#### Phase 0：Day-0 Garmin API 實測與離線測試樣本（Data 層前置閘門）

*   **Checkpoint 0**：實際執行探測腳本確認 7 類端點與 Token 端點格式、`rhr_bpm` 來源、`activitylist` 分頁與單次回應 `< 256 KB`，產出去敏 Fixture JSON。

##### 0.1 `.gitignore` (Create)
*   **Type / Scope**: Repository Hygiene
*   **Proposed Changes**: 排除 `local.properties`、`.gradle/`、`build/`、`*.keystore`，以及 Day-0 未去敏暫存目錄 `tools/probe_output/`，防止真實手錶資料或金鑰誤提交。

##### 0.2 `tools/garmin_day0_probe.sh` (Create)
*   **Type / Scope**: Local Verification Script (Not bundled in APK)
*   **Proposed Changes**: 相依工具為 `curl` 與 `jq`；從環境變數 `GARMIN_PERSONAL_API_KEY` 讀取金鑰（執行範例：`GARMIN_PERSONAL_API_KEY="xxx" ./tools/garmin_day0_probe.sh`），輸出原始暫存至 `tools/probe_output/`。探測候選端點（Base URL `https://personal.connectapi.garmin.com`）：
    *   `POST /personalapitoken-service/personal-api/personal-api-key/token`（`Authorization: ApiKey $GARMIN_PERSONAL_API_KEY`）
    *   `GET /hrv-service/hrv/daily/{fromDate}/{toDate}`
    *   `GET /sleep-service/sleep/dailySleepSummariesByDate`（或 `/sleep-service/sleep/dailySleep`）
    *   `GET /wellness-service/wellness/dailyHeartRate`
    *   `GET /wellness-service/wellness/bodyBattery/reports/daily`
    *   `GET /usersummary-service/usersummary/daily`
    *   `GET /weight-service/weight/dateRange`（依 Swagger 實測確認實際 weight 路徑）
    *   `GET /activitylist-service/activities/search/activities?start=0&limit=20`
    印出各端點 HTTP status、byte size 與頂層鍵名，驗證安全分塊天數與 `rhr_bpm` 來源。

##### 0.3 `app/src/test/resources/fixtures/garmin/hrv_sample.json`, `sleep_sample.json`, `daily_hr_sample.json`, `body_battery_sample.json`, `user_summary_sample.json`, `weight_sample.json`, `activities_sample.json` (Create)
*   **Type / Scope**: Redacted JSON Test Fixtures
*   **Proposed Changes**: 存放 Day-0 實測取得並剝離個人 ID／地點／活動名稱後的真實 JSON 樣本（涵蓋正常日、缺值日、重訓與單車活動），作為鎖定 `GarminDtoMapper` 的基準。

---

#### Phase 1：Gradle 專案骨架與可編譯空殼 App

*   **Checkpoint 1**：`./gradlew :app:assembleDebug` 零錯誤產出空殼 APK。

##### 1.1 `gradlew`, `gradlew.bat`, `gradle/wrapper/gradle-wrapper.properties`, `gradle/wrapper/gradle-wrapper.jar`, `gradle.properties` (Create)
*   **Type / Scope**: Gradle Wrapper & Global Properties
*   **Proposed Changes**: 初始化 Gradle 8.11+ Wrapper，`gradle.properties` 設定 `android.useAndroidX=true`、`kotlin.code.style=official`、`org.gradle.jvmargs=-Xmx2048m`。

##### 1.2 `settings.gradle.kts`, `build.gradle.kts`, `gradle/libs.versions.toml` (Create)
*   **Type / Scope**: Gradle Build Configuration & Locked Version Catalog
*   **Proposed Changes**: 鎖定單一 `:app` 模組與主要版本線：
    *   Plugins：AGP `8.7.x`、Kotlin `2.1.x`、`org.jetbrains.kotlin.plugin.compose`、`org.jetbrains.kotlin.plugin.serialization`、KSP `2.1.x`、`androidx.room`（`2.6.x`）、**Kover**（`org.jetbrains.kotlinx.kover` `0.9.x`，供分支覆蓋率驗證）。
    *   App 依賴：Jetpack Compose BOM、Material 3、Room（`room-runtime`、`room-ktx`、`room-compiler`）、Ktor `3.0.x`（`ktor-client-okhttp`、`ktor-client-content-negotiation`、`ktor-serialization-kotlinx-json`；**禁用 `ktor-client-logging`**）、`androidx.datastore:datastore-preferences`、`com.google.crypto.tink:tink-android`。不引入 `security-crypto`、FIT SDK、`navigation-compose` 或 Firebase。
    *   Test 依賴：統一 **JUnit 4**（`junit:junit:4.13.2`，不啟用 `useJUnitPlatform()`）、`androidx.test:core-ktx`、`org.robolectric:robolectric`、`androidx.room:room-testing`、`io.ktor:ktor-client-mock`、`org.jetbrains.kotlinx:kotlinx-coroutines-test`。

##### 1.3 `app/build.gradle.kts`, `app/src/main/AndroidManifest.xml`, `app/src/main/res/xml/data_extraction_rules.xml`, `app/src/main/res/values/strings.xml` (Create)
*   **Type / Scope**: Android Module Config, Manifest, Backup Exclusion Rules & Strings
*   **Proposed Changes**:
    *   `app/build.gradle.kts`：啟用 Compose、設定 `room { schemaDirectory("$projectDir/schemas") }`、`testOptions.unitTests.isIncludeAndroidResources = true`，以及 Kover 覆蓋率規則（`domain.analytics.*` 與 `domain.coach.*` >= 90% branch；`GarminDtoMapper`、`DiagnosticLogger` 與 Room Upsert/Transaction >= 85% branch）。
    *   `AndroidManifest.xml`：註冊 `android:name=".RabangVitalsApp"`、`INTERNET`、`ACCESS_NETWORK_STATE`、`android:allowBackup="false"`、`android:fullBackupContent="false"`、`android:dataExtractionRules="@xml/data_extraction_rules"`。
    *   `data_extraction_rules.xml`：於 `<cloud-backup>` 與 `<device-transfer>` 同時加入 `<exclude domain="database" path="." />`、`<exclude domain="sharedpref" path="." />`、`<exclude domain="file" path="." />`，徹底排除 `rabang_vitals.db`、`rabang_tink_keyset_prefs.xml` 與 `datastore/`。

##### 1.4 `app/src/main/java/com/rabang/vitals/RabangVitalsApp.kt`, `app/src/main/java/com/rabang/vitals/MainActivity.kt` (Create — Phase 1 Placeholder, Wired in Phase 4)
*   **Type / Scope**: Application & Activity Skeleton
*   **Proposed Changes**: Phase 1 建立可編譯的空殼 `RabangVitalsApp` 與 `MainActivity`（顯示 `Rabang Vitals` 佔位畫面），確保專案骨架於 Phase 1 即可通過 `assembleDebug`；於 Phase 4 接線至 `AppContainer` 與 4 頁 Compose UI。

---

#### Phase 2：純 Kotlin Domain 層與確定性單元測試

*   **Checkpoint 2**：`./gradlew :app:testDebugUnitTest :app:koverVerifyDebug`（針對 `domain/`）全數通過且達 `>= 90%` branch coverage。

##### 2.1 `app/src/main/java/com/rabang/vitals/domain/model/BiometricModels.kt` (Create)
*   **Type / Scope**: Pure Kotlin Domain Models (`camelCase` properties)
*   **Proposed Changes**: 定義：
    *   `Sex { MALE, FEMALE }`
    *   `ActivityCategory { STRENGTH, CYCLING, RUNNING, OTHER }`
    *   `MuscleGroup { QUADS_GLUTES, HAMSTRINGS_CALVES, CHEST, BACK, SHOULDERS, ARMS, CORE }`
    *   `PainOrIllnessLevel { NONE, MILD_SORENESS, JOINT_PAIN, ILLNESS_SYMPTOM }`
    *   `MotivationState { HIGH, NORMAL, HESITANT, LOW_LAZY, EXHAUSTED }`（明註 `HESITANT` 與 `LOW_LAZY` 計入 G1 猶豫日分母）
    *   `DailyBiometrics`、`ActualActivity`（`startEpochSec: Long`, `durationMin: Int`, `avgHr: Int?`, ...）、`StrengthTag`（`garminActivityId`, `muscleGroups: Set<MuscleGroup>`, `rpe: Int?`, `isDismissed: Boolean`, `taggedAtEpochSec: Long`）、`MorningCheckIn`（`date`, `painOrIllnessLevel`, `painLocationNote`, `motivationState`, `updatedAtEpochSec`）。

##### 2.2 `app/src/main/java/com/rabang/vitals/domain/model/AnalyticsModels.kt` (Create)
*   **Type / Scope**: Pure Kotlin Domain Models (In-Memory Computed Analytics)
*   **Proposed Changes**: 定義：
    *   `AnalyticsStatus { READY, WARMING_UP, INSUFFICIENT_DATA }`
    *   `AlertFlag { NORMAL, WATCH, ALERT }`
    *   `AcwrStatus { READY, COLD_START }`
    *   `BaselineStats(median: Double?, mad: Double?, sigma: Double?, winsorizedMean: Double?, zScore: Double?, daysUsed: Int, isWarmingUp: Boolean)`（`daysUsed == 0` 時統計值為 `null`）
    *   `ComputedDailyAnalytics(recoveryStatus: AnalyticsStatus, recoveryScore: Int?, availableMetricsCount: Int, alertFlag: AlertFlag, lnHrvBaseline: BaselineStats, rhrBaseline: BaselineStats, sleepBaseline: BaselineStats, ewmaAcute: Double?, ewmaChronic: Double?, acwr: Double?, acwrStatus: AcwrStatus, weightDelta7dKg: Double?)`
    *   `MuscleGroupStatus(group: MuscleGroup, hoursSinceLastTrained: Double?, sessions7d: Int, exposedSrpe7d: Int)`、`CardioSummary7d(totalSessions7d: Int, hoursSinceLastCardio: Double?, lowerBodyCardioSessions7d: Int, hoursSinceLastLowerBodyCardio: Double?)`、`UntaggedStrengthSession(date: String, durationMin: Int)`、`FatigueLedger7d`。

##### 2.3 `app/src/main/java/com/rabang/vitals/domain/model/PlanAndCoachModels.kt` (Create)
*   **Type / Scope**: Pure Kotlin Domain Models (Plan & Coach)
*   **Proposed Changes**: 定義：
    *   `TrainingGoalPhase { BULKING, CUTTING, ENDURANCE, MAINTENANCE }`
    *   `PlanCategory { STRENGTH, CARDIO, REST, OTHER }`、`PlanSource { USER_BOOKED, AI_ADOPTED }`、`PlanStatus { PLANNED, COMPLETED, CANCELLED }`
    *   `MessageRole { USER, ASSISTANT }`、`AttributionCategory { LIKELY_MENTAL_FRICTION, LOCAL_MUSCLE_FATIGUE, SYSTEMIC_FATIGUE, READY_TO_TRAIN }`、`HelpfulnessRating { HELPFUL, NOT_HELPFUL }`
    *   `SuggestedActionType { ADD, REPLACE, CANCEL }`、`SuggestedItemStatus { PENDING, ADOPTED }`
    *   `UserProfile(sex: Sex, hrMaxBpm: Int?, trainingGoalPhase: TrainingGoalPhase, trainingGoalNote: String)`、`PlannedSession`、`CoachHistoryTurn(role: MessageRole, contentText: String, adoptedSummary: String?)`、`SuggestedSessionItem(itemId: String, actionType: SuggestedActionType, targetPlanId: Long?, date: String, title: String, category: PlanCategory, targetMuscles: Set<MuscleGroup>, plannedDurationMin: Int?, plannedIntensity: String?, rationale: String, touchesUserBooked: Boolean, status: SuggestedItemStatus)`、`CoachMessage`、`CoachContextSnapshot`、`CoachTurnResult`、`SyncEndpointError`、`SyncBatchResult`。

##### 2.4 `app/src/main/java/com/rabang/vitals/domain/port/WearableDataSource.kt`, `app/src/main/java/com/rabang/vitals/domain/port/CoachService.kt` (Create)
*   **Type / Scope**: Domain Port Interfaces
*   **Proposed Changes**:
    *   `WearableDataSource`：`suspend fun fetchSyncBatch(startDate: LocalDate, endDate: LocalDate): SyncBatchResult`（僅回傳純 Domain `biometrics`、`activities` 與 `endpointErrors`）。
    *   `CoachService`：`suspend fun sendMessage(snapshot: CoachContextSnapshot, recentHistory: List<CoachHistoryTurn>, userPrompt: String): Result<CoachTurnResult>`。

##### 2.5 `app/src/main/java/com/rabang/vitals/domain/analytics/BaselineCalculator.kt` (Create)
*   **Type / Scope**: Pure Kotlin Analytics Engine
*   **Proposed Changes**: 實作輸入值域校驗（`hrv > 0`、`rhr in 30..120`、`sleep in 0..100`）、無數據洩漏 `[D-60..D-1]` MAD-Winsorized 基準線、`sigma = max(1.4826 * MAD, minDispersionFloor)`、Winsorized mean 中心、`[-3.0, +3.0]` 裁切、`daysUsed == 0` 全空值回傳與 `daysUsed < 7` 時 `zScore = null`。

##### 2.6 `app/src/main/java/com/rabang/vitals/domain/analytics/RecoveryScoreCalculator.kt` (Create)
*   **Type / Scope**: Pure Kotlin Analytics Engine
*   **Proposed Changes**: 實作 Technical Plan §5.2 之 4 級狀態優先序（含 `sleep == null && hrv == null` 未結算 RHR 防護）、`ln(HRV)` 0.45 / `RHR` 0.30（反向）/ `Sleep Score` 0.25 截斷線性映射與動態權重重分配、`roundToInt()` 捨入，以及單向負面 `NORMAL | WATCH | ALERT` 標記（僅 `ln(HRV)` 與 `RHR`）。

##### 2.7 `app/src/main/java/com/rabang/vitals/domain/analytics/CardioLoadAcwrCalculator.kt` (Create)
*   **Type / Scope**: Pure Kotlin Analytics Engine
*   **Proposed Changes**: 排除 `STRENGTH` 活動；對非重訓且具 `avgHr` 活動計算 Banister TRIMP（`HR_rest` 取 `[D-60..D-1]` 中位數 RHR，`< 7` 天採 `60`；`hrMaxBpm == null || hrMaxBpm <= hrRest` 回傳 `0.0`）；自 `seriesStartDate = max(earliestBiometricOrActivityDate, today.minusDays(59))` 至 `today` 逐日加總補 `0.0`，以首 7 日平均初始化 `EWMA_0`、自 `t = 1` 遞迴至 `N - 1`（`2.0/8.0` 與 `2.0/29.0`），強制 `N >= 14 && ewmaChronic >= 15.0` 才輸出 `acwr`。

##### 2.8 `app/src/main/java/com/rabang/vitals/domain/analytics/MuscleFatigueLedgerCalculator.kt` (Create)
*   **Type / Scope**: Pure Kotlin Analytics Engine
*   **Proposed Changes**: 接收 `nowEpochSec: Long`，讀取 `endEpochSec >= nowEpochSec - 168L * 3600L` 之實際活動；已補標重訓對 7 大 `MuscleGroup` 各累計 `exposedSrpe7d`（`rpe == null` 時跳過 sRPE 累加），`hoursSinceLastTrained = max(0.0, (nowEpochSec - endEpochSec) / 3600.0)`；有氧彙整至 `CardioSummary7d`（`lowerBodyCardio` 僅計 `CYCLING | RUNNING`）；凡 `tag == null || tag.muscleGroups.isEmpty()` 之重訓列入 `untaggedStrengthSessions7d`。

##### 2.9 `app/src/main/java/com/rabang/vitals/domain/coach/ContextSnapshotBuilder.kt`, `app/src/main/java/com/rabang/vitals/domain/coach/ProposalValidator.kt` (Create)
*   **Type / Scope**: Domain De-identification & Two-Stage Guardrails
*   **Proposed Changes**:
    *   `ContextSnapshotBuilder`：組裝 §6 去識別化快照（含 `weightDelta7dKg` 計算：`[D-2..D]` 最新減 `[D-9..D-6]` 最接近 `D-7`；`planned_sessions_4d` 僅保留 `PLANNED | COMPLETED` 並含 `targetMuscles`/`plannedDurationMin`/`plannedIntensity`；未填晨間檢核時 `morning_check_in = null`）。
    *   `ProposalValidator`：兩階段檢核（解析時＋採納交易內）——過濾超出 `[today..today+3]` 日期、空標題、無效枚舉、非 `REST` 零時長、以及 `ADD` 帶非空 `targetPlanId` 或 `REPLACE`/`CANCEL` 缺 `targetPlanId` 之非法項；若 `REPLACE`/`CANCEL` 之 `targetPlanId` 指向既有 `USER_BOOKED && PLANNED` 行程，或 `ADD` 提案與同日既有 `USER_BOOKED && PLANNED` 行程並存，標記 `touchesUserBooked = true`。

##### 2.10 `app/src/test/java/com/rabang/vitals/domain/analytics/BaselineCalculatorTest.kt`, `app/src/test/java/com/rabang/vitals/domain/analytics/RecoveryScoreCalculatorTest.kt`, `app/src/test/java/com/rabang/vitals/domain/analytics/CardioLoadAcwrCalculatorTest.kt`, `app/src/test/java/com/rabang/vitals/domain/analytics/MuscleFatigueLedgerCalculatorTest.kt`, `app/src/test/java/com/rabang/vitals/domain/coach/ContextSnapshotBuilderTest.kt`, `app/src/test/java/com/rabang/vitals/domain/coach/ProposalValidatorTest.kt` (Create)
*   **Type / Scope**: Pure Kotlin JUnit 4 Unit Tests
*   **Proposed Changes**: 覆蓋 `hrv <= 0`、`daysUsed == 0`、`MAD == 0`、Winsorized mean、`[-3, +3]` 裁切、`< 7` 天 `zScore = null`、未結算 RHR 防護、`availableMetricsCount` 為 `3/3`、`2/3`、`1/3`、`0/3` 之權重重分配、單向負面 `WATCH`/`ALERT`、TRIMP 排除 `STRENGTH` 與固定 `HR_rest`、EWMA 首 7 日平均初始化與 `< 14` 天防護、168 小時時鐘微偏與 `isDismissed = true` 仍列 `untaggedStrengthSessions7d`、`weightDelta7dKg` 邊界、快照零 PII／零 GPS 外洩，以及 `ProposalValidator` 兩階段規則。

---

#### Phase 3：Data 層（Room、Tink、Garmin／Gemini REST、Repositories）與整合單測

*   **Checkpoint 3**：`./gradlew :app:testDebugUnitTest :app:koverVerifyDebug` 全數通過（含 Robolectric Room 交易／合併測試與 Ktor MockEngine 測試）。

##### 3.1 `app/src/main/java/com/rabang/vitals/data/local/entity/ActualEntities.kt`, `app/src/main/java/com/rabang/vitals/data/local/entity/PlanEntities.kt`, `app/src/main/java/com/rabang/vitals/data/local/entity/CoachEntities.kt`, `app/src/main/java/com/rabang/vitals/data/local/entity/OpsEntities.kt`, `app/src/main/java/com/rabang/vitals/data/local/entity/RoomConverters.kt` (Create)
*   **Type / Scope**: Room Entities (8 Tables) & Minimal TypeConverter
*   **Proposed Changes**: 以下以 SQL 欄位名標示型別（Kotlin 屬性採 `camelCase` 搭配 `@ColumnInfo(name = "...")`，時間戳記一律為 Epoch Seconds `_epoch_sec`）：
    *   `daily_biometrics`：`date: String (PK)`, `hrv_nightly_ms: Double?`, `rhr_bpm: Int?`, `sleep_score: Int?`, `sleep_duration_min: Int?`, `body_battery_high: Int?`, `weight_kg: Double?`, `body_fat_pct: Double?`。
    *   `actual_activities`：`garmin_activity_id: String (PK)`, `date: String (Indexed)`, `start_epoch_sec: Long`, `activity_type: String`, `category: ActivityCategory`, `duration_min: Int`, `avg_hr: Int?`, `max_hr: Int?`, `calories: Int?`, `distance_m: Double?`。
    *   `activity_strength_tags`：`garmin_activity_id: String (PK/FK -> actual_activities, onDelete = ForeignKey.RESTRICT)`, `muscle_groups: Set<MuscleGroup>`, `rpe: Int?`, `is_dismissed: Boolean`, `tagged_at_epoch_sec: Long`。
    *   `morning_check_ins`：`date: String (PK)`, `pain_or_illness_level: PainOrIllnessLevel`, `pain_location_note: String?`, `motivation_state: MotivationState`, `updated_at_epoch_sec: Long`。
    *   `planned_sessions`：`id: Long (PK, autoGenerate = true)`, `date: String (Indexed)`, `title: String`, `category: PlanCategory`, `target_muscles: Set<MuscleGroup>`, `planned_duration_min: Int?`, `planned_intensity: String?`, `source: PlanSource`, `status: PlanStatus`, `updated_at_epoch_sec: Long`。
    *   `coach_messages`：`id: Long (PK, autoGenerate = true)`, `thread_date: String (Indexed)`, `role: MessageRole`, `content_text: String`, `attribution_category: AttributionCategory?`, `helpfulness_rating: HelpfulnessRating?`, `context_snapshot_json: String?`, `suggested_items_json: String?`（由 Data 層 `@Serializable` `SuggestedSessionItemDto` 顯式序列化，維持 Domain 零序列化依賴）, `token_input: Int?`, `token_output: Int?`, `created_at_epoch_sec: Long`。
    *   `raw_garmin_payloads`：複合主鍵 `(endpoint: String, date_range_key: String)`, `fetched_at_epoch_sec: Long`, `json_blob: String`。
    *   `diagnostic_events`：`id: Long (PK, autoGenerate = true)`, `timestamp_epoch_sec: Long (Indexed)`, `category: DiagCategory`（`GARMIN_TOKEN | GARMIN_SYNC | GEMINI_COACH | PLAN_ADOPTION`）, `status: DiagStatus`（`SUCCESS | PARTIAL | RATE_LIMITED | AUTH_ERROR | NETWORK_ERROR | SCHEMA_ERROR`）, `http_code: Int?`, `latency_ms: Long`, `summary: String`, `coach_message_id: Long?`。
    *   `RoomConverters.kt`：僅實作 `Set<MuscleGroup>` 與各 Enum 轉換器（不為 `String?` 欄位寫無用 Converter）。

##### 3.2 `app/src/main/java/com/rabang/vitals/data/local/dao/ActualDao.kt`, `app/src/main/java/com/rabang/vitals/data/local/dao/PlanDao.kt`, `app/src/main/java/com/rabang/vitals/data/local/dao/CoachDao.kt`, `app/src/main/java/com/rabang/vitals/data/local/dao/OpsDao.kt`, `app/src/main/java/com/rabang/vitals/data/local/RabangDatabase.kt` (Create)
*   **Type / Scope**: Room DAOs & Database (`rabang_vitals.db`)
*   **Proposed Changes**: 實作 `daily_biometrics` 欄位級非空 merge upsert（`@Transaction` 先讀既有列再以 `new ?: existing` 合併 `@Upsert`，嚴禁 `REPLACE`）、`actual_activities` 與 `morning_check_ins` 之 `@Upsert`（嚴禁 `REPLACE`）、近 48 小時未標記重訓查詢（`(start_epoch_sec + duration_min * 60) >= nowEpochSec - 48 * 3600`、`start_epoch_sec >= appInstallEpochSec`、`category == STRENGTH` 且未標記未略過）、當日 `coach_messages` `ORDER BY created_at_epoch_sec DESC LIMIT 12` 查詢，以及 `raw_garmin_payloads`（60 天）與 `diagnostic_events`（14 天）清理查詢。

##### 3.3 `app/src/main/java/com/rabang/vitals/data/local/prefs/SecurePrefsStore.kt` (Create)
*   **Type / Scope**: Encrypted Secrets & Profile Store (`datastore-preferences` + Google Tink)
*   **Proposed Changes**: 啟動呼叫 `AeadConfig.register()`，以 `AndroidKeysetManager`（Keyset 檔名 `rabang_tink_keyset_prefs`、`masterKeyUri = "android-keystore://rabang_master_key"`、AES256-GCM）加密 Base64 密文存於 `rabang_prefs.preferences_pb`；**建構子接受 `Aead` 介面注入**（供 JVM/Robolectric 單測替換），遇 `GeneralSecurityException` 時清除損毀密文並回報狀態引導重設金鑰。同步管理 `UserProfile`（新安裝預設 `sex = MALE`、`hrMaxBpm = null`、`trainingGoalPhase = MAINTENANCE`、`trainingGoalNote = ""`；年齡輸入範圍 `10..100` 依 `(208 - 0.7 * age).roundToInt()` 寫入 `hrMaxBpm`，手動 `hrMaxBpm` 範圍 `100..230`）、`app_install_epoch_sec` 與 `last_auto_sync_epoch_sec`。

##### 3.4 `app/src/main/java/com/rabang/vitals/data/diagnostics/DiagnosticLogger.kt` (Create)
*   **Type / Scope**: Observability & Redaction Utility
*   **Proposed Changes**: 統一寫入輕量 `diagnostic_events` 並提供遮罩匯出函式——嚴格排除 `coach_messages.content_text`、`pain_location_note` 與 `raw_garmin_payloads`，僅匯出 App 版本／系統資訊與經正則遮罩（`ApiKey`、`Bearer`、`x-goog-api-key`）的近 14 天事件摘要。

##### 3.5 `app/src/main/java/com/rabang/vitals/data/remote/garmin/GarminPersonalApiDataSource.kt`, `app/src/main/java/com/rabang/vitals/data/remote/garmin/GarminDtoMapper.kt` (Create)
*   **Type / Scope**: Garmin Personal API REST Adapter
*   **Proposed Changes**: 實作 `WearableDataSource`（接受外部注入 `HttpClient`，於呼叫端 `VitalsRepository.syncMutex` 臨界區內執行，內部不設第二把 `Mutex`）；每次請求同時覆寫 `connectTimeoutMillis`、`socketTimeoutMillis`、`requestTimeoutMillis` 為 `15_000L`；處理 Bearer Token 23 小時主動刷新與 `401` 單次重試、單分塊內空主體 `HTTP 500` 二分切分重試、`activitylist` 分頁、`429` 尊重 `Retry-After` 或 `1s → 2s → 4s` 退避（最多 3 次）；單端點成功即封存原始 JSON 至 `OpsDao` 並以 `DiagnosticLogger` 記錄各端點事件；依 Day-0 Fixture 鎖定 `GarminDtoMapper`。

##### 3.6 `app/src/main/java/com/rabang/vitals/data/remote/gemini/GeminiRestCoachService.kt`, `app/src/main/java/com/rabang/vitals/data/remote/gemini/GeminiSchemas.kt` (Create)
*   **Type / Scope**: Gemini REST Adapter & OpenAPI 3.0 Schema
*   **Proposed Changes**: 實作 `CoachService`（接受外部注入 `HttpClient`）；呼叫常數端點 `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent`（鎖定模型 `gemini-2.5-flash`），以 `x-goog-api-key` Header 傳金鑰，覆寫 `connectTimeoutMillis`/`socketTimeoutMillis`/`requestTimeoutMillis` 為 `45_000L`；`generationConfig` 帶 `responseMimeType = "application/json"`、`responseSchema`（嚴格 OpenAPI 3.0 `"nullable": true`、無 `anyOf`/`additionalProperties`）、`temperature = 0.3`、`maxOutputTokens = 2048` 與巢狀 `thinkingConfig = { "thinkingBudget": 0 }`；`systemInstruction` 載入繁中角色與狀態約束；歷史訊息反轉為 `ASC`、映射 `ASSISTANT -> "model"` 並附 `[已採納：...]` 摘要；驗證 `finishReason == "STOP"`，擷取 `usageMetadata` Token 數並為每筆提案賦予 UUID `itemId`，區分 `429` 與 `5xx` 寫入 `DiagnosticLogger`。

##### 3.7 `app/src/main/java/com/rabang/vitals/data/repository/VitalsRepository.kt`, `app/src/main/java/com/rabang/vitals/data/repository/CoachRepository.kt` (Create)
*   **Type / Scope**: Application Repositories
*   **Proposed Changes**:
    *   `VitalsRepository`：持有單一 `syncMutex`、注入 `java.time.Clock` 與 `applicationScope`，暴露 `syncState: StateFlow<SyncUiState>` 與 `clockTickFlow: MutableStateFlow<Long>`（`ON_START` 與手動刷新更新以防止跨午夜過期）。28 天回填切分為 4 個 7 天區間逐塊呼叫 `fetchSyncBatch` 並即刻寫入 `ActualDao`；受 15 分鐘 Cooldown 控管前景增量同步；管理 60 天原始 JSON 清理、10 秒重訓補標（事後補標重設 `isDismissed = false`；略過寫入 `muscleGroups = emptySet(), rpe = null, isDismissed = true`）與晨間檢核；以 `Flow.combine` 即時發射 `ComputedDailyAnalytics` 與 `FatigueLedger7d`。
    *   `CoachRepository`：負責 `planned_sessions` CRUD；組裝快照與當日最近 12 則歷史呼叫 `GeminiRestCoachService`；僅於成功且通過 `ProposalValidator` 後以 `database.withTransaction` 原子寫入 `USER` 列與 `ASSISTANT` 列（僅 `ASSISTANT` 列存 `attribution_category`、`context_snapshot_json` 並支援更新 `helpfulness_rating`）；逐項核准透過 `database.withTransaction` 二次驗證 `item.status == PENDING`、無同批重複 `targetPlanId` 且目標列仍為 `PLANNED`，任一衝突整批回滾，通過則執行 `ADD`/`REPLACE`/`CANCEL` 並將對應 `itemId` 改為 `ADOPTED`。

##### 3.8 `app/src/test/java/com/rabang/vitals/data/remote/garmin/GarminDtoMapperTest.kt`, `app/src/test/java/com/rabang/vitals/data/remote/gemini/GeminiRestCoachServiceTest.kt`, `app/src/test/java/com/rabang/vitals/data/local/CoachAdoptionTransactionTest.kt`, `app/src/test/java/com/rabang/vitals/data/local/ActualUpsertMergeTest.kt`, `app/src/test/java/com/rabang/vitals/data/diagnostics/DiagnosticLoggerTest.kt` (Create)
*   **Type / Scope**: JUnit 4 + Robolectric + Ktor MockEngine Tests
*   **Proposed Changes**: 驗證 Day-0 JSON 解析與空主體 `500` 二分重試；以 `ktor-client-mock` 驗證 Gemini `x-goog-api-key` Header、`thinkingBudget = 0`、`"model"` Role 映射、`ASC` 順序、`finishReason != STOP` 拒絕與 `429` 分流；以 Robolectric 記憶體 Room DB 驗證 `daily_biometrics` 欄位級 merge、`actual_activities` `@Upsert` 不覆蓋或刪除 `activity_strength_tags`、`database.withTransaction` 核准與衝突整批回滾；驗證除錯包零對話原文與零明文金鑰。

---

#### Phase 4：DI 接線、4 頁 Jetpack Compose UI 與專案文件

*   **Checkpoint 4**：`./gradlew :app:assembleDebug :app:testDebugUnitTest :app:koverVerifyDebug :app:lintDebug` 全數通過。

##### 4.1 `app/src/main/java/com/rabang/vitals/di/AppContainer.kt` (Create) & `app/src/main/java/com/rabang/vitals/RabangVitalsApp.kt` (Modify)
*   **Type / Scope**: Manual DI Container & Application Wiring
*   **Proposed Changes**: 組裝 `applicationScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)`、`Clock.systemDefaultZone()`、`RabangDatabase`、`SecurePrefsStore`、`DiagnosticLogger`、共用 `HttpClient(OkHttp)`（`expectSuccess = false`、安裝 `HttpTimeout` 與 `ContentNegotiation`）、兩組 Adapter、純 Kotlin 計算器與兩組 Repository。於 `RabangVitalsApp.onCreate()` 派發至 `applicationScope` 背景初始化 `app_install_epoch_sec` 與清理 14 天前 `diagnostic_events`（嚴禁主執行緒存取 Room）。

##### 4.2 `app/src/main/java/com/rabang/vitals/presentation/theme/Theme.kt`, `app/src/main/java/com/rabang/vitals/presentation/theme/Color.kt` (Create)
*   **Type / Scope**: Material 3 Color Tokens & Dark Theme
*   **Proposed Changes**: 定義深炭黑背景色系、高對比白色主色（`Primary`）與狀態語意色（正常／警戒／需調整預約提醒）。

##### 4.3 `app/src/main/java/com/rabang/vitals/MainActivity.kt` (Modify)
*   **Type / Scope**: Single-Activity Host & Tab Navigation
*   **Proposed Changes**: 以純 `enum AppTab { TODAY, PLAN, COACH, SETTINGS }`＋`Scaffold(bottomBar)` 切換 4 頁（`DebugScreen` 作為 Settings 內子狀態切換）；於 `ON_START` 更新 `clockTickFlow`，於 `ON_RESUME` 檢查已設定 Garmin Key 後觸發受 15 分鐘 Cooldown 節流的自動同步。

##### 4.4 `app/src/main/java/com/rabang/vitals/presentation/today/TodayScreen.kt`, `app/src/main/java/com/rabang/vitals/presentation/today/TodayViewModel.kt` (Create)
*   **Type / Scope**: Compose Screen & ViewModel (Depends on `VitalsRepository` & `CoachRepository`)
*   **Proposed Changes**: 實作手動刷新鈕、非阻斷式頂部睡眠提醒橫幅、恢復分數與客觀指標展開卡（含睡眠時長、Body Battery、體重／體脂、心血管 ACWR、7 天肌群帳本與有氧摘要）、晨間主觀檢核卡（`pain_location_note` 上限 100 字元）、近 48 小時未標記重訓補標卡（依該活動 `activity.date` 未取消 `STRENGTH` 計畫預選 7 大肌群 Chip＋預設 RPE 7 滑桿＋略過鈕，另附 `ModalBottomSheet` 檢視與補標近 14 天歷史重訓），以及今日計畫完成勾選。

##### 4.5 `app/src/main/java/com/rabang/vitals/presentation/plan/PlanScreen.kt`, `app/src/main/java/com/rabang/vitals/presentation/plan/PlanViewModel.kt` (Create)
*   **Type / Scope**: Compose Screen & ViewModel
*   **Proposed Changes**: 實作未來 4 天（`D0..D3`）`Plan` 時間軸（區分「自行預約」與「AI 核准」）、新增預約運動／休息日對話框、單筆取消或點擊完成，以及「手動重新評估」按鈕（跳轉至 Coach 頁並預填固定文案：「我的預約課表有異動，請依據最新恢復狀態與未來空檔重新評估未來 4 天建議。」待使用者送出）。

##### 4.6 `app/src/main/java/com/rabang/vitals/presentation/coach/CoachScreen.kt`, `app/src/main/java/com/rabang/vitals/presentation/coach/CoachViewModel.kt` (Create)
*   **Type / Scope**: Compose Screen & ViewModel
*   **Proposed Changes**: 未填 Gemini Key 時顯示設定引導；已填時提供當日多輪對話流、一鍵評估鈕（固定提示詞：「今天有點猶豫要不要練，請依客觀數據與主觀檢核幫我判斷偏心理惰性還是生理疲勞，並給出今日與未來 3 天建議。」）、AI 回覆附 G1「有幫助／無幫助」回饋鈕與可逐項勾選核准建議卡片（觸及 `USER_BOOKED` 顯示橘色調整提醒標籤）；失敗時於 `failedPendingPrompt` 保留輸入提供重試列，`429` 顯示配額上限提示。

##### 4.7 `app/src/main/java/com/rabang/vitals/presentation/settings/SettingsScreen.kt`, `app/src/main/java/com/rabang/vitals/presentation/settings/DebugScreen.kt`, `app/src/main/java/com/rabang/vitals/presentation/settings/SettingsViewModel.kt` (Create)
*   **Type / Scope**: Compose Screens & ViewModel
*   **Proposed Changes**: 管理 Garmin（必填）與 Gemini（選填）API Key 與完整免費層隱私聲明（涵蓋對話、病痛備註、預約標題與目標備註）、個人參數（性別、`hr_max_bpm` 或年齡 `10..100` 依 Tanaka 公式換算、階段目標與目標備註上限 100 字元；未填妥必填 Garmin Key 與有效 `hr_max_bpm` 時停用「開始 28 天回填」按鈕），以及 Debug 子頁檢視 14 天 `diagnostic_events` 與複製遮罩後除錯包。

##### 4.8 `README.md` (Create) & `plan.md` (Modify)
*   **Type / Scope**: Project Documentation
*   **Proposed Changes**:
    *   `README.md`：撰寫 *rabang* 命名由來、系統架構 Mermaid 圖、Day-0 `tools/garmin_day0_probe.sh` 與 API Key 設定教學、本地封存與去識別化／免費層隱私聲明，以及本地建置與測試指令。
    *   `plan.md`：於檔頭加上註記，指向 [rabang-vitals-design.md](./docs/designs/rabang-vitals-design.md) 為權威規格，避免新舊規格並存混淆。

---

### Verification Plan

*   **Day-0 Live Contract Check**: 執行 `GARMIN_PERSONAL_API_KEY="xxx" ./tools/garmin_day0_probe.sh` 確認 7 類端點與 Token 端點實際回應、`rhr_bpm` 來源、`activitylist` 分頁與 payload 體積均 `< 256 KB`，並更新去敏測試樣本至 `app/src/test/resources/fixtures/garmin/`。
*   **Compilation & Build**: `./gradlew :app:assembleDebug` 零錯誤產出可安裝 APK。
*   **Unit & Fixture Tests**: `./gradlew :app:testDebugUnitTest` 全數通過（JUnit 4 + Robolectric Room 交易與合併測試 + Ktor MockEngine 測試）。
*   **Test Coverage Verification**: `./gradlew :app:koverVerifyDebug` 通過——`domain/analytics/` 與 `domain/coach/` 達 **>= 90% branch coverage**；`GarminDtoMapper`、`DiagnosticLogger` 與 Room Upsert／Transaction 邏輯達 **>= 85% branch coverage**。
*   **Static Analysis & Linting**: `./gradlew :app:lintDebug` 之 `Error` / `Fatal` 等級問題為 0，且無安全或棄用 API 相關警告（確認 `allowBackup="false"`、`fullBackupContent="false"`、`data_extraction_rules.xml` 完整、零 `security-crypto`、零 `ktor-client-logging`、零硬編碼金鑰）。
*   **Manual 14-Day Real-World Trial Verification**:
    1.  首次輸入金鑰完成 28 天回填，驗證無崩潰且 `raw_garmin_payloads` 封存完整，首頁未湧現 48 小時前的歷史補標卡。
    2.  連續 14 天執行前景同步（耗時 `<= 15s`）、重訓 10 秒補標、「心理惰性 vs. 生理疲勞」對話評估與 G1 回饋標記。
    3.  實測關閉網路、模擬 `429` 與輸入錯誤 Gemini Key 時 App 正常降級顯示本地指標與既有課表，並驗證複製出的除錯包不含對話原文、病痛備註與明文金鑰。
    4.  第 14 天檢視目標達標率：猶豫日建議標記為 `HELPFUL` 達 `>= 80%`、核准課表完成率 `>= 70%`、崩潰次數 `= 0`。

---

*Drafted with EGM*
