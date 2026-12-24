# Rabang Vitals MVP — 技術設計文件

*   **Author:** shihchi
*   **Status:** Proposed
*   **Date:** 2026-12-24

--------------------------------------------------------------------------------

## Overview

**Rabang Vitals** 是一款單人自用、無後端伺服器的 Android（Kotlin / Jetpack Compose / Room）個人健康恢復與動態訓練虛擬教練 App。名稱取自臺灣黑熊（*Ursus thibetanus formosanus*）胸前白色 V 字條紋的太魯閣語 **rabang**，結合英文 **Vitals**（生命徵象）。

系統透過官方 **Garmin Connect Personal API**（純 JSON 摘要端點）拉取個人近 2–4 週的生理指標、體重體脂與活動紀錄，於本地端以**純 Kotlin 確定性引擎**計算個人基準線、每日恢復分數、心血管負荷（TRIMP / ACWR）與近 7 天肌群／RPE 疲勞帳本；再透過**雲端 Gemini API（BYOK）**提供多輪對話式虛擬教練，協助使用者分辨當天的不想動究竟是「心理惰性（偷懶）」還是「真實的系統性或局部疲勞」，並結合使用者事前預約的運動項目或休息日，動態產出可供逐項挑選核准的未來 3–4 天訓練計畫。

本設計文件涵蓋第一階段（MVP v0.1），核心目的是讓作者盡快上線進行為期 **14 天（兩週）的真實生活實測**，驗證這套系統在日常訓練決策中的參考價值。

## The Problem

目前使用 Garmin Connect 進行日常訓練管理時，存在四個實際決策斷點：

1. **無法客觀區分「想偷懶」與「真的身體疲勞」**：早上醒來或下班後覺得不想練時，主觀感受常混雜心理惰性、工作壓力與真實生理疲勞。Garmin Connect 只呈現分散的原始數字（HRV、靜息心率、睡眠分數、Body Battery），沒有跨指標對照個人基準線與近期訓練紀錄的綜合判讀，導致使用者容易出現兩種決策失誤：
   * 把「心理不想動」誤判成疲勞而跳過訓練，拖累階段目標（例如增重期漸進超負荷）。
   * 把「真實系統性過勞或局部肌群未恢復」硬當成偷懶而硬撐，提高受傷與過度訓練風險。
2. **純有氧負荷模型看不見重訓的局部疲勞**：使用者的實際訓練常混合有氧運動（例如單車通勤、跑步）與同日重訓。僅靠心率計算的心血管負荷（TRIMP）會系統性低估重訓造成的肌肉與神經疲勞；若前三天已做過下半身重訓加上高量有氧，系統若缺乏 7 天肌群與 RPE 紀錄，就會開出衝突課表。
3. **缺少具上下文的動態 3–4 天調整機制**：靜態課表無法因應使用者事前預約的特定活動（例如某天預約單車騎乘、球類或休息日）因天候／行程臨時取消、前晚沒睡好、或當天實際改練其他項目而即時重整後續 3–4 天安排。
4. **計畫與實際混在一起容易造成負荷失真**：若系統把「事前預約的未來運動／原訂課表」與「Garmin 實際同步進來的運動紀錄」混為一談，就會重複計算訓練負荷，導致疲勞評估失準。

**核心解法**：將「客觀生理計算」與「虛擬教練推論」拆層——由本地純 Kotlin 確定性引擎負責所有公開統計與生理公式（零 LLM 數學計算），並嚴格分離「計畫（Plan）」與「實際（Actual）」資料；再把去識別化後的客觀證據與使用者主觀體感交給雲端 Gemini 多輪對話教練，給出帶數據依據的「該練／改部位／降強度／真該休」判讀與 3–4 天課表建議。

## Goals

第一版（MVP v0.1）以「14 天個人真實實測」為驗證單位，達成以下可量化成功標準：

*   **G1 — 「偷懶 vs. 真正疲勞」具依據的判讀價值**：
    *   每日評估皆輸出明確的客觀狀態歸因（例如：`生理就緒，主觀偏低屬心理惰性`、`局部肌群疲勞，建議換部位`、`系統性恢復不足，建議降載或休息`），並強制附上對應的本地計算數據（`ln(HRV)` z-score、RHR 偏差、近 7 天目標肌群距上次小時數與 RPE 負荷、ACWR）。
    *   14 天實測中，當使用者於晨間主觀填報「猶豫要不要練／偏不想動」的日期，系統提供的判讀與調整建議被使用者判定為「具實質參考價值（有助做出更好決定）」的比例達 **>= 80%**。
*   **G2 — 動態 3–4 天課表實用性與控制權**：
    *   使用者能透過多輪對話調整未來 3–4 天建議，並以**逐項挑選核准**方式納入計畫清單；使用者自行預約的運動項目與休息日不會被 AI 未經確認覆蓋。
    *   14 天實測期間，使用者手動核准納入的計畫課表，其實際點擊完成率達 **>= 70%**（排除天候等不可抗力取消）。
*   **G3 — 零摩擦日常操作與穩定同步**：
    *   前景開啟 App 觸發同步至完成本地重算的端對端耗時 **<= 15 秒**（一般日常增量同步，不含首次 28 天回填）。
    *   重訓活動同步進 App 後，使用者完成「肌群＋RPE」補標的單次操作時間 **<= 10 秒**。
    *   連續 14 天日常使用下，出現 **0 次**因 `MAD == 0`、缺值、`256 KB` 回應截斷或網路斷線導致的未預期崩潰（Crash）或空白畫面。
*   **G4 — 明確的隱私邊界與可除錯性**：
    *   所有送往雲端 Gemini 的結構化資料快照完成 **100% 去識別化**（零姓名、零 Garmin 帳號 ID、零 GPS 座標與路線名稱），設定頁明確揭示免費層條款風險與對話文字注意事項。
    *   每次 Garmin 同步與 AI 推論皆留存本地原始封存與除錯事件（14 天保留期），確保實測期間任何異常分數或排課失誤皆可在本地重現與追查。

## Non-Goals

為避免開發膨脹並確保盡快進入 14 天實測，以下項目明確排除於 MVP v0.1 之外：

*   **飲食與熱量追蹤**：不包含 MyFitnessPal CSV 匯入、餐食照片紀錄或 AI Vision 營養素估算。
*   **地端小模型整合**：不實作 Pixel 地端 Gemini Nano（ML Kit GenAI Prompt API / AICore），僅保留介面層設計空間。
*   **Garmin `.FIT` 二進位檔解析**：不引入 Garmin FIT SDK，不下載或解析 `.FIT` 檔內的逐秒心率與自動辨識重訓動作組數。
*   **進階睡眠與邊緣生理防呆**：不包含 Borbély 睡眠債／就寢推算（`SleepNeedCalculator`）、跨時區時差保護（Jet-Lag Guard）、SpO₂ ≥ 3 讀數中位數與恢復分數扣分、呼吸頻率異常雷達、白天小睡 35% 折抵、社交時差計算，以及 Today/7D/30D 視覺化趨勢圖表。
*   **背景自動輪詢與手錶同步**：不強制實作 WorkManager 背景睡眠輪詢、同日活動結束後自動背景重評，以及 Garmin Connect IQ 手錶 25 字推送（`WatchSyncBridge`）。
*   **多用戶與多穿戴平台實作**：不建置後端伺服器，不實作 Health Connect、Apple Health、Oura 或 MiBand 的實際資料源（僅保留薄型 `WearableDataSource` 介面）。

## Open Questions

以下技術未知項保留於設計過程中追蹤，待實測或後續章節逐一收斂：

*   **OQ1（Day-0 必要實測）**：作者實際佩戴的 Garmin 錶款在 `personal.connectapi.garmin.com` 各端點（`hrv`、`sleep`、`dailyHeartRate`、`activities`、`bodyBattery`、`weight`）回傳的確切 JSON 欄位名稱、巢狀結構與單次請求安全天數（避免觸發 256 KB 空主體 `HTTP 500` 或 31 天查詢上限）。
*   **OQ2（室內重訓心率可得性）**：Garmin `activitylist-service` 回傳的室內重訓活動摘要是否穩定包含 `averageHR`；若常缺值或失真，確認重訓項目是否一律優先以 Foster sRPE（`時長 * RPE`）作為心血管／綜合負荷備援。
*   **OQ3（離散度下限參數微調）**：`MAD == 0` 防護所需的 `minDispersionFloor`（目前預估 RHR `1.0 bpm`、`ln(HRV)` `0.05`、Sleep Score `3.0`）需以 Day-0 拉取的作者 28 天真實資料驗證是否過鬆或過嚴。

## Critical User Journeys (CUJs)

### CUJ 1: 首次啟用、金鑰設定與 2–4 週初始回填

*   **Given**: 使用者剛在 Android 手機安裝 Rabang Vitals，已從 Garmin Connect Web 取得個人 Personal API Key，並備妥 Google Gemini API Key（BYOK）。
*   **When**: 使用者在設定頁輸入兩組 API Key（閱讀並確認 Gemini 免費層隱私與對話文字提醒）、填寫個人基本參數（性別、`HR_max` 或年齡、階段訓練目標如「增重」），並點擊「開始初始同步」。
*   **Then**:
    1. 兩組 API Key 經 DataStore + Google Tink 加密儲存，不以明文留存於 SharedPreferences 或日誌。
    2. 系統向 Garmin Personal API 換取 Bearer Token，分批拉取近 28 天身體生理資料（HRV、RHR、睡眠、體重），並以單次輕量請求拉取近 28 天活動摘要 JSON（不強迫補標歷史肌群）。
    3. 原始 JSON 寫入 `raw_garmin_payloads`，純 Kotlin 引擎計算出初始基準線、恢復分數與 ACWR，首頁顯示今日恢復狀態（若歷史天數未滿門檻則清楚標示尚在暖機期，而非顯示錯誤數字）。

### CUJ 2: 晨間「偷懶 vs. 真正疲勞」判讀與 3–4 天課表動態調整

*   **Given**: 使用者已累積至少 7 天生理紀錄與近期實際運動紀錄；昨晚戴錶睡覺且手錶已同步至 Garmin Connect Mobile；使用者早晨感到提不起勁、猶豫今天是否該練。
*   **When**: 使用者開啟 App（自動前景同步或點擊手動刷新），完成昨晚睡眠／HRV 入帳後，花 5 秒填寫晨間 2 題主觀檢核（1. 身體有無局部痠痛／關節不適／生病前兆；2. 今日主觀訓練意願與精神狀態），並進入虛擬教練對話頁詢問「今天有點懶得動，我該照練還是休息？」。
*   **Then**:
    1. 若昨晚睡眠尚未同步進 Garmin 雲端，首頁顯示「等待昨晚睡眠同步」提示卡，同時提供手動刷新與「略過睡眠先評估」按鈕，不以過期數據硬算。
    2. 系統組裝去識別化後的確定性快照（今日 `ln(HRV)` / RHR / 睡眠 z-score、恢復分數、異常標記、ACWR、7 天肌群／RPE 帳本、未來 3–4 天使用者已預約的運動／休息日、階段目標與晨間主觀填報）送往 Gemini。
    3. 教練回覆明確區分「心理惰性 vs. 真實疲勞」並引用客觀數據說明理由，同時產出未來 3–4 天獨立建議卡片（若觸及使用者自行預約的項目或休息日則掛上調整提醒標籤）。
    4. 使用者可透過多輪對話進一步討論（例如「右膝有點緊，把明天腿換成背」），並在最終建議卡片中**逐項勾選核准**想採納的課表寫入計畫表（`Plan`），未勾選項目不寫入。

### CUJ 3: 重訓後 10 秒肌群與 RPE 補標（分離計畫與實際）

*   **Given**: 使用者剛完成一場重訓並透過 Garmin 手錶同步至 Garmin Connect，且計畫表（`Plan`）中今日原訂課表為「上肢推（胸／肩／三頭）」。
*   **When**: 使用者開啟 Rabang Vitals 並觸發前景同步。
*   **Then**:
    1. 新的重訓活動寫入實際活動表（`Actual`），首頁直接浮現一張輕量待標記卡片，自動依今日計畫預選肌群籌碼（`[胸] [肩] [手臂]`）並提供 1–10 RPE 滑桿。
    2. 使用者確認或微調肌群與 RPE 後一鍵送出（全程 <= 10 秒），7 天肌群疲勞帳本立即更新（僅讀取 `Actual` 表，不影響 `Plan` 表）。
    3. 使用者在今日計畫卡片上手動點擊「完成」標記執行率；即使實際練的內容與原訂不同，隔日復盤一律以 `Actual` 表紀錄為準。

### CUJ 4: 使用者自訂預約運動項目、臨時取消與疲勞改期建議

*   **Given**: 使用者可於未來日期自由預約任意運動項目或休息日（不強制設定每週重複規則，例如在明天預約一筆「1 小時單車騎乘」、或某天預約「球類／長跑／休息日」）；過去 3 天實際紀錄包含一次下半身重訓與一次高強度有氧。
*   **When**: 情境 A：因天候（如下雨）或行程異動，使用者於計畫頁取消原本預約的運動項目，並點選「手動重新評估」。情境 B：預約未取消，但早晨同步後下肢疲勞與心血管負荷偏高，教練主動在建議卡片中提出「過去 3 天下肢負荷偏高，建議明日先取消或改期已預約的單車項目、改為休息或上肢訓練」。
*   **Then**:
    1. 情境 A 中，該筆預約卡片於計畫表（`Plan`）標記為已取消，重新評估時教練依更新後的空檔與恢復狀態調整後續 3–4 天建議。
    2. 情境 B 中，系統絕不擅自刪除或覆蓋使用者自行預約的項目，而是由 AI 在建議卡片明確標註「建議調整已預約項目」並附上數據理由；唯有使用者主動勾選核准該建議卡片，計畫表中的預約狀態才會更新。
    3. 實際執行並同步進 Garmin 的運動活動一律寫入 `Actual` 計算 TRIMP 與肌群帳本；未來未發生的預約項目僅存在於 `Plan` 作為排程上下文，兩者永不重複加總。

### CUJ 5: 離線、Token 過期或 Gemini 異常時的降級與本地除錯

*   **Given**: 使用者開啟 App 時處於無網路狀態，或 Garmin API Key／Gemini API Key 過期／回傳錯誤（`401`、`429`、`500`）。
*   **When**: 使用者嘗試同步資料或發送教練對話。
*   **Then**:
    1. 若遇 Garmin Bearer Token 過期，系統自動重新換發並重試一次；若 API Key 本身失效（`401/403`），首頁顯示明確提示卡引導至設定頁更換 Key。
    2. 若離線或 Gemini 回傳錯誤／JSON 格式解析失敗，App 不崩潰、不出現空白頁，完整保留本地計算出的恢復分數、7 天肌群帳本與既有核准課表，並顯示重試按鈕。
    3. 錯誤詳情、HTTP 狀態、AI 快照與 Token 用量寫入 `diagnostic_events`（14 天保留期），使用者可於設定內 Debug 頁檢視並一鍵複製遮罩金鑰後的除錯包。

## Technical Plan (Architecture)

### 1. 高層架構與分層邊界

系統採精簡版 **Clean Architecture（Ports & Adapters）**，嚴格區分「資料擷取」、「純 Kotlin 確定性引擎」、「去識別化 AI 介面」與「Compose UI」，完全於單機 Android 執行（無後端伺服器）。

```mermaid
flowchart TD
    UI["Presentation Layer (Jetpack Compose + Material 3)"]
    VM["ViewModels / UseCases"]
    Engine["Domain: Deterministic Analytics Engine (Pure Kotlin)"]
    DeId["Domain: ContextSnapshotBuilder (De-identification)"]
    Validator["Domain: ProposalValidator (User-Booked Guard)"]

    subgraph Ports["Domain Ports (Interfaces)"]
        WPort["WearableDataSource"]
        CPort["CoachService"]
    end

    subgraph Adapters["Data Layer (Adapters & Local Storage)"]
        Garmin["GarminPersonalApiDataSource (Ktor REST)"]
        Gemini["GeminiRestCoachService (Ktor REST, BYOK)"]
        RoomDB["Room SQLite (Actual / Plan / Coach / Raw / Diagnostics)"]
        Secrets["SecurePrefs (DataStore + Google Tink)"]
    end

    UI --> VM
    VM --> Engine
    VM --> DeId
    VM --> Validator
    VM --> WPort
    VM --> CPort
    VM --> RoomDB
    WPort -.-> Garmin
    CPort -.-> Gemini
    Garmin --> Secrets
    Garmin --> RoomDB
    Gemini --> Secrets
    DeId --> RoomDB
    Engine --> RoomDB
```

*   **單向數據與確定性邊界**：LLM 絕不執行任何數學計算。所有基準線、恢復分數、TRIMP、ACWR 與 7 天肌群帳本均由純 Kotlin 無狀態函數計算，並完整附帶單元測試。
*   **精簡抽象層（反過度設計）**：僅保留 `WearableDataSource` 與 `CoachService` 兩個窄介面，MVP 各僅實作一個 Adapter（`GarminPersonalApiDataSource`、`GeminiRestCoachService`），不預寫 Health Connect 或 Gemini Nano 的空殼實作。

---

### 2. 資料流：前景同步、確定性重算與對話核准

```mermaid
sequenceDiagram
    participant U as User
    participant App as Android App (VM + Engine)
    participant G as Garmin Personal API
    participant DB as Room SQLite
    participant AI as Gemini REST API

    U->>App: 開啟 App 或點擊手動刷新
    App->>G: 換發/使用 Bearer Token，拉取增量 JSON 摘要
    G-->>App: HRV / Sleep / RHR / Weight / Activities JSON
    App->>DB: 封存原始 JSON (raw_garmin_payloads) 並寫入 Actual 表
    App->>App: 執行純 Kotlin 確定性引擎重算 (Baselines / Recovery / ACWR / Muscle Ledger)
    App->>DB: 寫入 daily_analytics (標註 engine_version)
    App-->>U: 顯示今日恢復與「偷懶 vs. 疲勞」歸因（若無昨晚睡眠則顯示等待卡與略過出口）

    U->>App: 填寫晨間主觀檢核 / 對話詢問教練
    App->>App: 組裝去識別化 ContextSnapshot (~1.5k tokens)
    App->>AI: POST generateContent (responseSchema JSON)
    AI-->>App: { reply_zh_tw, attribution_summary, suggested_items[] }
    App->>App: ProposalValidator 檢核是否觸及 USER_BOOKED 項目
    App->>DB: 寫入 coach_messages 與 coach_suggested_items (status=PENDING)
    App-->>U: 顯示教練回覆與可逐項勾選的建議卡片

    U->>App: 勾選特定建議項目點擊「納入計畫」
    App->>DB: 僅將核准項目寫入 planned_sessions (source=AI_ADOPTED)
```

---

### 3. 本地資料模型（Room SQLite 與加密設定）

核心資料表嚴格切分為 **Actual（實際）**、**Plan（計畫）**、**Coach（對話與建議）** 與 **Ops（封存與除錯）** 四個群組，確保「每日復盤與生理負荷只讀 Actual，未來排程上下文才讀 Plan」。

| 群組 | 資料表 | 核心欄位與設計重點 |
| :--- | :--- | :--- |
| **Actual** | `daily_biometrics` | `date (PK)`, `hrv_nightly_ms`, `rhr_bpm`, `sleep_score`, `sleep_duration_min`, `body_battery_high`, `weight_kg`, `body_fat_pct`, `sleep_synced_at` |
| **Actual** | `actual_activities` | `garmin_activity_id (PK)`, `date`, `start_epoch_sec`, `activity_type`, `duration_min`, `avg_hr`, `max_hr`, `calories`, `distance_m`, `computed_trimp`, `load_source (TRIMP \| SRPE)`（不存活動名稱與 GPS，避免敏感位置外洩） |
| **Actual** | `activity_strength_tags` | `garmin_activity_id (PK/FK)`, `muscle_groups_csv`（8 大固定分類）, `rpe (1..10)`, `tagged_at`（支援 10 秒補標） |
| **Actual** | `morning_check_ins` | `date (PK)`, `pain_or_illness_level (NONE \| MILD_SORENESS \| JOINT_PAIN_OR_ILLNESS)`, `pain_location_note`, `motivation_state (HIGH \| LOW_LAZY \| SYSTEMIC_TIRED)`, `created_at` |
| **Actual** | `daily_analytics` | `date (PK)`, `engine_version`, `baseline_days_used`, `ln_hrv_z`, `rhr_z`, `sleep_z`, `recovery_score (0..100 \| null)`, `completeness_ratio`, `alert_flag (NORMAL \| WATCH \| ALERT)`, `ewma_acute`, `ewma_chronic`, `acwr (null if <14d)`, `attribution_hint` |
| **Plan** | `planned_sessions` | `id (PK)`, `date`, `title`, `category (STRENGTH \| CARDIO \| REST \| OTHER)`, `target_muscles_csv`, `planned_duration_min`, `planned_intensity`, `source (USER_BOOKED \| AI_ADOPTED)`, `status (PLANNED \| COMPLETED \| CANCELLED)`, `updated_at` |
| **Coach** | `coach_messages` | `id (PK)`, `thread_date (Indexed, YYYY-MM-DD)`, `role (USER \| ASSISTANT)`, `content_text`, `context_snapshot_json`, `token_input`, `token_output`, `created_at`（以單日索引切分對話串，避免過期體感污染上下文） |
| **Coach** | `coach_suggested_items` | `id (PK)`, `message_id (FK)`, `action_type (ADD \| MODIFY_BOOKED \| CANCEL_BOOKED)`, `target_plan_id (nullable)`, `date`, `title`, `category`, `target_muscles_csv`, `planned_duration_min`, `rationale`, `touches_user_booked (Boolean)`, `status (PENDING \| ADOPTED \| DISMISSED)` |
| **Ops** | `raw_garmin_payloads` | `id (PK)`, `endpoint`, `date_range_key`, `fetched_at`, `json_blob`（2–4 週摘要約 2–5 MB，支援離線重算） |
| **Ops** | `diagnostic_events` | `id (PK)`, `timestamp`, `category (GARMIN_SYNC \| ANALYTICS \| GEMINI_API)`, `status (OK \| ERROR)`, `http_code`, `latency_ms`, `summary`, `redacted_payload`（保留 14 天自動清理） |

**加密金鑰與偏好設定（Jetpack DataStore + Google Tink）**：
*   以 `AndroidKeysetManager`（AES256-GCM AEAD）加密儲存 `garmin_api_key`、`garmin_bearer_token`、`garmin_token_expires_at`、`gemini_api_key`。
*   明文偏好（Proto/Preferences DataStore）存 `sex (MALE \| FEMALE)`、`hr_max_bpm`、`training_goal_phase`（例如 `BULKING`、`CUTTING`、`ENDURANCE`、`MAINTENANCE`＋簡短文字備註）、`gemini_free_tier_ack`、`gemini_model_name`（預設 `gemini-2.5-flash`）。

---

### 4. Garmin Connect Personal API 同步設計

*   **端點與驗證**：
    *   Base URL：`https://personal.connectapi.garmin.com`
    *   Token 換發：`POST /personalapitoken-service/personal-api/personal-api-key/token`（Header `Authorization: ApiKey <key>`）取得 Bearer Token，快取效期並在滿 23 小時前主動換發；遇資料端點回 `401` 時重試換發一次，若換發端點本身回 `401/403` 則於首頁顯示更換 API Key 提示卡。
    *   純 JSON 摘要端點（不使用 `.FIT` 下載）：`hrv-service`、`sleep-service`、`wellness-service`（dailyHeartRate / bodyBattery）、`usersummary-service`、`weight` 與 `activitylist-service`。確切欄位映射於 Day-0 實測鎖定（見 OQ1）。
*   **初始回填與日常增量策略**：
    *   **初始 28 天回填**：生理指標依端點限制以 **7 天為一塊（Chunk）**循序拉取（避免觸發 31 天上限、256 KB 空主體 `HTTP 500` 與 `429` 限流，遇 `429` 採指數退避）；運動活動以 `activitylist-service` **單次查詢近 28 天摘要 JSON**（不強迫補標歷史肌群）。
    *   **日常增量同步**：僅在前景開啟 App 或點擊刷新時觸發，拉取近 2 天（含昨日與今日）以涵蓋跨午夜同步延遲。
    *   **睡眠就緒閘門**：若今日 `daily_biometrics.sleep_synced_at` 為空，首頁維持「等待昨晚睡眠同步」卡片並提供「重新整理」與「略過睡眠直接評估」按鈕，防止未入帳前拿殘缺資料硬算。

---

### 5. 純 Kotlin 確定性生理演算法引擎

所有計算位於 `domain/analytics/`，零外部框架依賴、100% 公開公式與單元測試覆蓋：

1.  **`BaselineCalculator`（MAD-Winsorized 滾動基準線）**
    *   取 `[D-60..D-1]`（無數據洩漏，初期由 28 天回填自然累積至 60 天）之歷史有效值。
    *   計算中位數 $M$ 與中位數絕對偏差 $\text{MAD} = \text{median}(|x_i - M|)$。
    *   **`MAD == 0` 防護**：$\sigma = \max(1.4826 \times \text{MAD},\ \sigma_{\min})$（預設 $\sigma_{\min}$：`ln(HRV)=0.05`、`RHR=1.0 bpm`、`SleepScore=3.0`），並於 Winsorize 邊界 $[M - 3\sigma,\ M + 3\sigma]$ 後重新估計基準中心；最終 z-score 裁切於 $[-3.0,\ +3.0]$。
    *   歷史有效天數 `< 7` 時標記 `WARMING_UP`，停用異常警報。
2.  **`RecoveryScoreCalculator`（可解釋每日恢復分數 0–100）**
    *   基礎權重：`ln(HRV)` 45%（正向）、`RHR` 30%（反向，即 $-z_{\text{RHR}}$）、`Sleep Score` 25%（正向）。
    *   單項分轉換採可解釋線性映射：$\text{subScore} = \text{clamp}(70 + 15 \times z_{\text{dir}},\ 0,\ 100)$（基準線 $z=0$ 對應 70 分、$+2\sigma \to 100$、$-2\sigma \to 40$）。
    *   **缺值動態權重重分配**：僅對當日有值的指標按原比例重算權重並輸出 `completeness_ratio`（如 `2/3`）；若 `0/3` 全部缺值則回傳 `recovery_score = null`（`INSUFFICIENT_DATA`）。
    *   **簡易異常標記**：當 `ln(HRV)` z-score $\le -1.5$ 或 `RHR` z-score $\ge +1.5$ 標記 `ALERT`；單一指標偏離達 $1.0\sigma$ 標記 `WATCH`；其餘 `NORMAL`。
3.  **`LoadAndAcwrCalculator`（Banister TRIMP ＋ Foster sRPE ＋ EWMA-ACWR）**
    *   **Banister 指數型 TRIMP**（Banister, 1991）：針對有 `avg_hr` 的實際活動計算 $\text{TRIMP} = D \times \Delta\text{HR}_r \times 0.64 \times e^{b \cdot \Delta\text{HR}_r}$，其中 $\Delta\text{HR}_r = \text{clamp}\big(\frac{\text{HR}_{\text{avg}} - \text{HR}_{\text{rest}}}{\text{HR}_{\max} - \text{HR}_{\text{rest}}},\ 0,\ 1\big)$，性別係數 $b = 1.92$（男）/ $1.67$（女）。
    *   **Foster sRPE 備援**：若活動缺少心率（或室內重訓無心率）但有填 RPE，改以公開 Foster sRPE 公式（`duration_min * rpe`，並以常數係數對齊 TRIMP 量級且標記 `load_source = SRPE`）。
    *   **EWMA-ACWR**（Williams et al., 2017）：急性衰減係數 $\lambda_a = \frac{2}{7+1} = 0.25$、慢性衰減係數 $\lambda_c = \frac{2}{28+1} \approx 0.069$。強制冷啟動防護：須累積 `>= 14` 天活動歷程且 `ewma_chronic >= 15.0` 才輸出比值，否則回傳 `null`。
4.  **`MuscleFatigueLedgerCalculator`（近 7 天 8 大肌群客觀帳本）**
    *   固定分類：`QUADS_GLUTES`、`HAMSTRINGS_CALVES`、`CHEST`、`BACK`、`SHOULDERS`、`ARMS`、`CORE`、`CARDIO_SYSTEMIC`。
    *   僅讀取近 7 天 `actual_activities` 與 `activity_strength_tags`（對單車／跑步等有氧活動自動計入 `CARDIO_SYSTEMIC` 與下肢輔助疲勞提示，無需手動補標）。
    *   輸出純客觀數值：`hours_since_last_trained`、`sessions_7d`、`rpe_weighted_load_7d`，不發明無文獻根據的恢復百分比。
5.  **`ReadinessClassifier`（「偷懶 vs. 真正疲勞」確定性歸因提示）**
    *   結合 `alert_flag`、`recovery_score`、`acwr`、今日目標肌群距上次小時數與 `morning_check_ins` 產生確定性歸因標籤（`LIKELY_MENTAL_FRICTION`、`LOCAL_MUSCLE_FATIGUE`、`SYSTEMIC_FATIGUE`、`READY_TO_TRAIN`、`INSUFFICIENT_DATA`），作為 Gemini 虛擬教練的硬性參考錨點。

---

### 6. 去識別化管線與 Gemini REST 虛擬教練契約

*   **`ContextSnapshotBuilder`（去識別化）**：
    *   送往 Gemini 的 JSON 快照嚴格排除姓名、Garmin ID、活動自訂名稱、GPS 座標／路線名；僅保留 `date`、星期幾、今日與 7 天基準對照數據、確定性 `attribution_hint`、8 大肌群帳本、`morning_check_ins`、階段訓練目標，以及未來 4 天 `planned_sessions`（清楚標註 `source = USER_BOOKED | AI_ADOPTED`）。
    *   控制單次快照大小在 **1,200–2,000 tokens**，不傳遞 28/60 天原始日序列。
*   **`GeminiRestCoachService`（直接 REST API）**：
    *   以 Ktor Client 呼叫 `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent`。
    *   以 `systemInstruction` 注入角色規範（繁體中文、嚴禁自行重算數字、須直接點出心理惰性 vs. 真實疲勞並引用快照數據、禁止假設使用者已自動同意改動 `USER_BOOKED` 項目）與最新 `ContextSnapshot`。
    *   對話歷史僅夾帶**當日（`thread_date`）`coach_messages` 近 10–12 輪**文字，防止跨日舊狀態污染與 Token 膨脹。
    *   透過 `generationConfig.responseMimeType = "application/json"` 與嚴格 `responseSchema` 強制輸出結構化回應：

```json
{
  "reply_zh_tw": "你的 ln(HRV) 位於基準線 +0.3σ、RHR 正常且胸肩已休 72 小時，今天不想動較偏向心理惰性...",
  "attribution_summary": "LIKELY_MENTAL_FRICTION",
  "suggested_items": [
    {
      "action_type": "ADD | MODIFY_BOOKED | CANCEL_BOOKED",
      "target_plan_id": "nullable_uuid_if_modifying_existing",
      "date": "2026-12-24",
      "title": "上肢推（胸／肩）中等容量",
      "category": "STRENGTH | CARDIO | REST | OTHER",
      "target_muscles": ["CHEST", "SHOULDERS", "ARMS"],
      "planned_duration_min": 50,
      "planned_intensity": "RPE 7-8",
      "rationale": "下肢昨天剛完成深蹲且明日有預約單車，今天安排上肢推不衝突"
    }
  ]
}
```

*   **本地 `ProposalValidator`**：解析 JSON 後由 Kotlin 程式碼查核 `target_plan_id` 與日期是否與現有 `USER_BOOKED` 項目重疊，自動標記 `touches_user_booked = true` 供 UI 渲染顯眼警示標籤；若 JSON 解析失敗或網路錯誤，寫入 `diagnostic_events` 並顯示安全降級與重試按鈕。

---

### 7. Presentation Layer（4 畫面精簡 UI）

以 Jetpack Compose + Material 3 建構深炭黑底色搭配俐落白 V（*rabang*）主視覺，MVP 收斂為 4 個底部導覽頁：

1.  **Today（今日總覽）**：前景同步狀態與睡眠就緒閘門、恢復分數與「偷懶 vs. 真正疲勞」歸因卡片（可展開看 `ln(HRV)` / RHR / Sleep / ACWR 明細）、晨間 2 題主觀填報卡、未標記重訓 10 秒快標卡（自動預選肌群＋RPE 滑桿）、今日計畫卡片（可一鍵點「完成」）。
2.  **Plan（未來 3–4 天計畫與預約）**：顯示今日起 4 天 `planned_sessions` 時間軸，區分「自行預約」與「AI 核准」標籤；提供「＋ 預約運動／休息日」、單筆取消／標記完成，以及「手動重新評估」按鈕。
3.  **Coach（虛擬教練對話）**：當日多輪對話介面；每則 AI 回覆下方附上可**逐項勾選核准**的建議卡片（觸及自行預約項目時顯示橘色調整提醒標籤），點擊「納入選取項目」即寫入 `planned_sessions`。
4.  **Settings & Debug（設定與除錯）**：API Key 管理與 Gemini 免費層隱私聲明、個人生理參數（性別、`HR_max`）與階段訓練目標設定、「由本地原始資料重算」按鈕，以及 14 天 `diagnostic_events` 檢視與去敏複製除錯包。

## Alternatives Considered

### Alternative A: 以 Pixel 地端 Gemini Nano（ML Kit GenAI / AICore）作為 MVP 主力 AI 引擎

*   **Pros**: 所有生理與訓練資料完全不離開手機，零 API 費用，可離線推論。
*   **Cons**: 地端小模型上下文視窗小、多約束條件（近 7 天肌群＋ACWR＋預約項目＋階段目標）的 3–4 天連貫排課與多輪對話能力不足，且繁體中文搭配嚴格 JSON Schema 的輸出穩定度偏低；同時將測試綁死在特定 Pixel 機型並增加 AICore 除錯成本。
*   **Reason for Rejection**: 本專案 MVP 的核心驗證在於「AI 教練能否給出有參考價值的偷懶 vs. 疲勞判讀與 3–4 天動態排課」。地端模型品質風險會直接污染核心假設驗證，因此改以雲端 Gemini BYOK＋結構化去識別化為主，僅透過 `CoachService` 介面保留未來實驗地端模型的空間。

### Alternative B: 引入 Garmin FIT SDK 下載並解析二進位 `.FIT` 檔

*   **Pros**: 可取得逐秒心率（提升高強度間歇訓練的 TRIMP 精準度）以及使用者在 Garmin Connect 手動編輯後的重訓動作組數紀錄。
*   **Cons**: 需引入龐大的舊式 Java FIT SDK JAR、為每筆活動增加額外的二進位下載與解壓流程；且手錶自動偵測重訓動作的雜訊極高（常見 Unknown 或誤判），在未逐組人工修正的前提下對肌群疲勞評估反而引入雜訊。
*   **Reason for Rejection**: 10 秒內 App 內手動補標肌群與 RPE 搭配 JSON 活動摘要，在兩週實測期的訊噪比與開發速度明顯優於 `.FIT` 解析；FIT SDK 留待未來有逐秒心率需求時再行評估。

### Alternative C: 純規則模板引擎（完全不使用 LLM）

*   **Pros**: 零 API 成本、零幻覺風險、100% 離線與確定性輸出。
*   **Cons**: 無法處理多輪自然語言微調（例如臨時反應右膝不適、協調下週行程），也難以在多變的主觀情境與個人預約行程間給出自然且具針對性的教練溝通。
*   **Reason for Rejection**: 無法滿足「虛擬教練多輪對話調整 3–4 天課表」的產品定位。最終採折衷分層：所有數學與異常門檻歸純 Kotlin 確定性引擎，語意合成與對話調整歸雲端 LLM。

### Alternative D: 對話自動覆寫計畫表（Auto-Apply）或合併 Plan／Actual 為單一資料表

*   **Pros**: 使用者少點一次核准確認；資料庫表數更少。
*   **Cons**: 若 LLM 誤解語意或產生幻覺，會靜默洗掉使用者自行預約的運動或休息日；若將未來預定運動與 Garmin 實際同步活動混在同表，會導致通勤或預約騎乘被重複計入 TRIMP／ACWR，且過期提案容易覆蓋盤中手動修改。
*   **Reason for Rejection**: 嚴格分離 `Plan` 與 `Actual` 並採「逐項挑選核准」，以極低的互動成本徹底消除負荷重複計算與誤覆蓋風險。

### Alternative E: 在 MVP 納入飲食追蹤（MFP 匯入／AI 餐食拍照）與進階生理模組（睡眠債、時差保護、手錶同步）

*   **Pros**: 增重期可一併監控熱量與蛋白質缺口，整體健康監控功能更完整。
*   **Cons**: MyFitnessPal CSV 匯出屬付費功能且手動搬運摩擦極高；AI 拍照估熱量與飲食紀錄實質上等同開發第二款獨立 App；Borbély 睡眠債、跨時區保護與 Connect IQ 藍牙通訊會將原本 1–2 週可交付的 MVP 拉長至 4–6 週，延遲核心假設的真實生活驗證。
*   **Reason for Rejection**: 違反 MVP「盡快上線進行 14 天實測」的最高優先原則，全部移入後續階段（Future Improvements）。

### Alternative F: 使用 `androidx.security:security-crypto` 與獨立版 Android Gemini SDK / Firebase AI Logic

*   **Pros**: 網路上舊範例多，初期照抄較快。
*   **Cons**: `security-crypto` 與獨立版 `com.google.ai.client.generativeai` 均已被 Google 官方棄用；而取代方案 Firebase AI Logic 需建立 Firebase 專案並引入 Google Services 依賴，對無後端單人 BYOK App 屬多餘負擔。
*   **Reason for Rejection**: 採用官方維護中的 Jetpack DataStore + Google Tink 管理金鑰，並以 Ktor Client 直接呼叫 Gemini REST API，零 Firebase 依賴且可完整記錄原始請求／回應與 Token 消耗。

--------------------------------------------------------------------------------

## Non-Functional Requirements

*   **Security & Privacy**:
    *   Garmin Personal API Key、24 小時 Bearer Token 與 Gemini BYOK API Key 一律透過 **Google Tink（AES256-GCM AEAD）＋ Jetpack DataStore** 加密儲存，嚴禁明文寫入 SharedPreferences、Room 或 Logcat。
    *   `ContextSnapshotBuilder` 強制執行結構化去識別化：不儲存也不傳送姓名、Garmin 帳號 ID、活動自訂標題、GPS 座標與路線名稱。
    *   設定頁明確揭露 Google AI Studio 免費層條款風險（輸入可能用於產品改善），並提醒使用免費層時避免於自由對話文字輸入個資或醫療病史；建議優先使用付費層 Key。
    *   Debug 頁「一鍵複製除錯包」須經過強制遮罩濾鏡（剔除任何 `ApiKey`、`Bearer`、`x-goog-api-key` 與完整對話私密段落）才輸出至剪貼簿。
*   **Performance, Quota & Token Budget**:
    *   前景日常增量同步（近 2 天）＋本地確定性引擎重算端對端耗時目標 **<= 15 秒**。
    *   首次 28 天回填採 7 天分塊循序拉取，嚴格控制單次回應遠低於 Garmin 256 KB 上限；遇 `HTTP 429` 執行指數退避重試（最多 3 次），單次活動摘要查詢以 1 次清單請求完成。
    *   Gemini 單輪輸入控制在約 **1,200–2,000 tokens 快照＋當日近 10–12 輪對話**，單人每日預估消耗約 15k–30k input tokens 與 5k output tokens（Paid Tier Gemini 2.5 Flash 成本約 USD 0.02–0.05／天）。
    *   本地儲存：`raw_garmin_payloads`（28–60 天摘要約 2–5 MB），`diagnostic_events` 自動保留近 14 天並於每次同步時清理過期紀錄。
*   **Reliability, Degradation & Replayability**:
    *   網路中斷、Garmin API 錯誤或 Gemini 逾時／JSON 解析失敗時，首頁與計畫頁必須維持完全可用（顯示最近一次本地確定性結果與核准課表），不可出現空白頁或閃退。
    *   所有衍生計算結果皆標註 `engine_version`，並提供設定頁「由本地 `raw_garmin_payloads` 重算全部指標」，確保調整數學參數或修補解析器時無需重打限流的 Garmin API。

--------------------------------------------------------------------------------

### Additional Resources

*   前置腦力激盪 RFC：[rabang-vitals-mvp.md](./rabang-vitals-mvp.md)
*   原始專案構想備忘：[plan.md](../../plan.md)
*   Garmin Connect Personal API 官方文件：`https://developer.garmin.com/gc-developer-program/personal/personal-api/`（Swagger：`personal.connectapi.garmin.com`）
*   公開運動生理學與統計公式來源：
    *   Banister, E. W. (1991). *Modeling elite athletic performance*（指數型 TRIMP）
    *   Foster, C. et al. (2001). *A new approach to monitoring exercise training*（Session RPE）
    *   Williams, S. et al. (2017). *Better way to determine the acute:chronic workload ratio?*（EWMA-ACWR）

### Future Improvements

*   **地端小模型混合架構（v0.2+）**：保留 `CoachService` 介面，待實測驗證雲端教練價值後，再評估將離線短摘要或重訓標籤推斷交給 Pixel Gemini Nano。
*   **進階生理模組與趨勢圖表（v0.2+）**：補上 `SleepNeedCalculator`（Borbély 睡眠債與就寢推算）、Today vs. 7D vs. 30D 趨勢圖、SpO₂／呼吸頻率 4 指標異常雷達、跨時區時差保護（Jet-Lag Guard）與 WorkManager 晨間背景同步。
*   **可選 `.FIT` 解析與穿戴擴充（v0.3+）**：視需求引入 FIT SDK 支援逐秒心率 TRIMP；實作 Health Connect / Oura / Apple Health Adapter 與 Garmin Connect IQ 手錶 25 字推送（`WatchSyncBridge`）。
*   **飲食與增重熱量連動（v0.3+）**：待核心訓練排課驗證成功後，視需求新增輕量每日熱量／蛋白質目標或 Health Connect 營養資料串接。

--------------------------------------------------------------------------------

## Detailed Implementation Plan

本實作計畫採**單一模組 Android App**（Package Root：`com.rabang.vitals`、`minSdk = 28`、`compileSdk = 35`、`targetSdk = 35`）搭配**手動建構子相依注入（`AppContainer`）**，刻意不引入 Hilt/Dagger 以縮短建置時間並保持兩週 MVP 的可測試性。實作順序由 **Day-0 API 實測樣本** → **純 Kotlin 確定性引擎與單元測試** → **Room／Tink／Garmin／Gemini 資料層** → **4 頁 Compose UI** 依序推進。

### Target Files to Create/Modify

#### 1. 專案建置與應用程式進入點

##### 1.1 `settings.gradle.kts` & `build.gradle.kts` & `gradle/libs.versions.toml` (Create)
*   **Type / Scope**: Gradle Build Configuration & Version Catalog
*   **Proposed Changes**: 設定單一 `:app` 模組、Kotlin 2.x、KSP（供 Room 編譯期產生程式碼）、Kotlinx Serialization、Jetpack Compose BOM、Material 3、Room、Ktor Client（`ktor-client-okhttp`、`ktor-client-content-negotiation`、`ktor-serialization-kotlinx-json`）、Jetpack DataStore、Google Tink Android（`tink-android`）以及 JUnit 5 / Kotlinx Coroutines Test。不引入 `security-crypto`、FIT SDK 或 Firebase。

##### 1.2 `app/build.gradle.kts` & `app/src/main/AndroidManifest.xml` (Create)
*   **Type / Scope**: Android Module Config & Manifest
*   **Proposed Changes**: 啟用 Compose、Room Schema Export（輸出至 `app/schemas/` 供版本追蹤）、`INTERNET` 與 `ACCESS_NETWORK_STATE` 權限；將 `android:allowBackup="false"` 關閉雲端自動備份以避免金鑰與本地健康資料庫外流。

##### 1.3 `app/src/main/java/com/rabang/vitals/RabangVitalsApp.kt` & `di/AppContainer.kt` (Create)
*   **Type / Scope**: Application Entrypoint & Manual DI Container
*   **Proposed Changes**: 初始化 Room Database、`SecurePrefsStore`（DataStore + Tink）、共用 Ktor `HttpClient`（含獨立逾時設定）、`GarminPersonalApiDataSource`、`GeminiRestCoachService`、純 Kotlin 確定性引擎與各 UseCase，並將 `AppContainer` 掛載於 `Application` 供 ViewModel Factory 取用。

##### 1.4 `app/src/main/java/com/rabang/vitals/MainActivity.kt` (Create)
*   **Type / Scope**: Single-Activity Compose Host
*   **Proposed Changes**: 承載 Material 3 深炭黑主題與 4 頁底部導覽容器（Today / Plan / Coach / Settings）。

---

#### 2. Day-0 Garmin API 實測與離線測試樣本

##### 2.1 `tools/garmin_day0_probe.sh` (Create)
*   **Type / Scope**: Local Verification Script (Not bundled in APK)
*   **Proposed Changes**: 透過環境變數讀取作者個人 Garmin API Key，依序呼叫 `token`、`hrv`、`sleep`、`dailyHeartRate`、`bodyBattery`、`usersummary`、`weight` 與 `activitylist` 端點，驗證實際欄位名稱與 7 天／28 天 payload 大小（確認遠低於 256 KB），並協助匯出去敏後的 JSON 測試樣本。

##### 2.2 `app/src/test/resources/fixtures/garmin/*.json` (Create)
*   **Type / Scope**: Redacted JSON Test Fixtures
*   **Proposed Changes**: 存放 Day-0 實測取得並去除個人識別欄位的真實手錶 JSON 回應（含正常日、缺值日、重訓活動與單車活動），供解析器與端對端重算單元測試離線重播。

---

#### 3. Domain 層：核心模型、介面與確定性引擎（純 Kotlin）

##### 3.1 `app/src/main/java/com/rabang/vitals/domain/model/BiometricModels.kt` (Create)
*   **Type / Scope**: Domain Models (Actual Biometrics & Activities)
*   **Proposed Changes**: 定義 `DailyBiometrics`、`ActualActivity`、`ActivityCategory`（`STRENGTH`、`CYCLING`、`RUNNING`、`OTHER`）、`MuscleGroup`（固定 8 大分類）、`StrengthTag`、`LoadSource`（`TRIMP`、`SRPE`）與 `MorningCheckIn`（`PainOrIllnessLevel`、`MotivationState`）。

##### 3.2 `app/src/main/java/com/rabang/vitals/domain/model/AnalyticsModels.kt` (Create)
*   **Type / Scope**: Domain Models (Analytics Output)
*   **Proposed Changes**: 定義 `BaselineStats`（`median`、`mad`、`sigma`、`zScore`、`daysUsed`、`isWarmingUp`）、`DailyAnalytics`（含 `engineVersion`、`recoveryScore`、`completenessRatio`、`alertFlag`、`ewmaAcute`、`ewmaChronic`、`acwr`、`attributionHint`）與 `MuscleGroupStatus`（`hoursSinceLastTrained`、`sessions7d`、`rpeWeightedLoad7d`）。

##### 3.3 `app/src/main/java/com/rabang/vitals/domain/model/PlanAndCoachModels.kt` (Create)
*   **Type / Scope**: Domain Models (Plan & Coach Proposals)
*   **Proposed Changes**: 定義 `PlannedSession`（`source: USER_BOOKED | AI_ADOPTED`、`status: PLANNED | COMPLETED | CANCELLED`）、`TrainingGoalPhase`、`UserProfile`、`CoachContextSnapshot`（去識別化結構）、`CoachMessage`、`SuggestedSessionItem`（含 `actionType`、`targetPlanId`、`touchesUserBooked`、`status`）與 `CoachTurnResult`。

##### 3.4 `app/src/main/java/com/rabang/vitals/domain/port/WearableDataSource.kt` & `CoachService.kt` (Create)
*   **Type / Scope**: Domain Port Interfaces
*   **Proposed Changes**:
    *   `WearableDataSource`：定義 `fetchBiometricsRange(startDate, endDate)` 與 `fetchActivitySummaries(startDate, endDate)`，回傳解析結果與原始 JSON 封存清單。
    *   `CoachService`：定義 `sendMessage(snapshot: CoachContextSnapshot, recentHistory: List<CoachTurnHistory>, userPrompt: String): Result<CoachTurnResult>`。

##### 3.5 `app/src/main/java/com/rabang/vitals/domain/analytics/BaselineCalculator.kt` (Create)
*   **Type / Scope**: Pure Kotlin Analytics Engine
*   **Proposed Changes**: 實作無數據洩漏 `[D-60..D-1]` 滾動 MAD-Winsorized 基準線、`sigma = max(1.4826 * MAD, minDispersionFloor)` 防除零邏輯、`[-3.0, +3.0]` z-score 裁切與 `< 7` 天暖機標記。

##### 3.6 `app/src/main/java/com/rabang/vitals/domain/analytics/RecoveryScoreCalculator.kt` (Create)
*   **Type / Scope**: Pure Kotlin Analytics Engine
*   **Proposed Changes**: 實作 `ln(HRV)` 45% / RHR 30%（反向）/ Sleep Score 25% 之線性單項映射（`clamp(70 + 15 * z_dir, 0, 100)`）、缺值動態權重重分配、`0/3` 缺值回傳 `null`（`INSUFFICIENT_DATA`），以及 `ln(HRV)` / RHR 簡易 `NORMAL | WATCH | ALERT` 標記。

##### 3.7 `app/src/main/java/com/rabang/vitals/domain/analytics/LoadAndAcwrCalculator.kt` (Create)
*   **Type / Scope**: Pure Kotlin Analytics Engine
*   **Proposed Changes**: 實作 Banister 指數型 TRIMP（依性別係數與 `HR_max`）、無心率活動 Foster sRPE 備援，以及 EWMA-ACWR（$\lambda_a = 0.25$、$\lambda_c \approx 0.069$，強制滿 14 天且 `ewmaChronic >= 15.0` 冷啟動防護）。

##### 3.8 `app/src/main/java/com/rabang/vitals/domain/analytics/MuscleFatigueLedgerCalculator.kt` & `ReadinessClassifier.kt` (Create)
*   **Type / Scope**: Pure Kotlin Analytics Engine
*   **Proposed Changes**:
    *   `MuscleFatigueLedgerCalculator`：純讀近 7 天 `Actual` 活動與重訓補標，產出 8 大分類客觀統計（含對單車／跑步自動計入 `CARDIO_SYSTEMIC` 與下肢輔助提示）。
    *   `ReadinessClassifier`：結合恢復分數、`alertFlag`、ACWR、7 天肌群帳本與 `MorningCheckIn` 產出「偷懶 vs. 真正疲勞」確定性歸因提示（`LIKELY_MENTAL_FRICTION`、`LOCAL_MUSCLE_FATIGUE`、`SYSTEMIC_FATIGUE`、`READY_TO_TRAIN`、`INSUFFICIENT_DATA`）。

##### 3.9 `app/src/main/java/com/rabang/vitals/domain/coach/ContextSnapshotBuilder.kt` & `ProposalValidator.kt` (Create)
*   **Type / Scope**: Domain De-identification & Guardrails
*   **Proposed Changes**:
    *   `ContextSnapshotBuilder`：組裝 ~1,200–2,000 tokens 之純去識別化 JSON 快照（剔除所有姓名、帳號 ID、活動自訂名稱與 GPS），整合今日確定性結果、7 天肌群帳本、主觀填報、階段目標與未來 4 天 `Plan` 清單。
    *   `ProposalValidator`：於本地檢核 Gemini 回傳的每筆 `SuggestedSessionItem`，對比現有 `USER_BOOKED` 項目並強制標註 `touchesUserBooked = true`，過濾不合法日期或空標題。

##### 3.10 `app/src/main/java/com/rabang/vitals/domain/usecase/*.kt` (Create)
*   **Type / Scope**: Application UseCases (`SyncGarminDataUseCase.kt`, `RecomputeAnalyticsUseCase.kt`, `SendCoachMessageUseCase.kt`, `AdoptSuggestedItemsUseCase.kt`, `TagStrengthWorkoutUseCase.kt`)
*   **Proposed Changes**: 封裝前景增量同步與 28 天分塊回填、由 `raw_garmin_payloads` 離線重算、發送對話並寫入建議卡片、使用者逐項核准寫入 `planned_sessions`（絕不自動覆蓋未選項目），以及 10 秒重訓補標後立即觸發當日帳本重算。

---

#### 4. Data 層：Room SQLite、Tink 加密與 REST Adapters

##### 4.1 `app/src/main/java/com/rabang/vitals/data/local/entity/*.kt` (Create)
*   **Type / Scope**: Room Entities (`ActualEntities.kt`, `PlanEntities.kt`, `CoachEntities.kt`, `OpsEntities.kt`)
*   **Proposed Changes**: 定義 Technical Plan 第 3 節列出的 10 張 Room 資料表與索引（`daily_biometrics`、`actual_activities`、`activity_strength_tags`、`morning_check_ins`、`daily_analytics`、`planned_sessions`、`coach_messages`、`coach_suggested_items`、`raw_garmin_payloads`、`diagnostic_events`）。

##### 4.2 `app/src/main/java/com/rabang/vitals/data/local/dao/*.kt` & `RabangDatabase.kt` (Create)
*   **Type / Scope**: Room DAOs (`BiometricsDao.kt`, `ActivityDao.kt`, `PlanDao.kt`, `CoachDao.kt`, `OpsDao.kt`) & Database
*   **Proposed Changes**: 提供 Flow 響應式查詢、單日對話串近 12 輪查詢、逐項核准交易寫入，以及 `diagnostic_events` 14 天過期清理查詢。

##### 4.3 `app/src/main/java/com/rabang/vitals/data/local/prefs/SecurePrefsStore.kt` (Create)
*   **Type / Scope**: Encrypted Secrets & Profile Store (DataStore + Google Tink)
*   **Proposed Changes**: 以 `AndroidKeysetManager`（AES256-GCM AEAD）加密存取 Garmin API Key、Bearer Token 與過期時間、Gemini API Key；同步管理使用者設定（性別、`HR_max`、階段訓練目標、免費層隱私確認狀態與自訂 Gemini 模型名稱預設 `gemini-2.5-flash`）。

##### 4.4 `app/src/main/java/com/rabang/vitals/data/remote/garmin/GarminPersonalApiDataSource.kt` & `GarminDtoMapper.kt` (Create)
*   **Type / Scope**: Garmin Personal API REST Adapter
*   **Proposed Changes**: 實作 `WearableDataSource`；處理 ApiKey 換發 Bearer Token（23 小時主動刷新、`401` 單次重試與 Key 失效明確錯誤碼）、生理端點 7 天分塊拉取、`429` 指數退避（最多 3 次）、單次 28 天活動摘要查詢、原始 JSON 封存，以及依 Day-0 樣本鎖定的 DTO 映射（剔除活動名稱與 GPS）。

##### 4.5 `app/src/main/java/com/rabang/vitals/data/remote/gemini/GeminiRestCoachService.kt` & `GeminiSchemas.kt` (Create)
*   **Type / Scope**: Gemini REST Adapter & JSON Schema Definition
*   **Proposed Changes**: 實作 `CoachService`；使用 Ktor 直接呼叫 `generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`，帶入繁體中文系統提示詞、去識別化快照、當日歷史對話與嚴格 `responseSchema`；記錄 `usageMetadata` Token 消耗與 HTTP 錯誤至 `diagnostic_events`。

##### 4.6 `app/src/main/java/com/rabang/vitals/data/diagnostics/DiagnosticLogger.kt` (Create)
*   **Type / Scope**: Observability & Redaction Utility
*   **Proposed Changes**: 統一寫入 `diagnostic_events` 並提供去敏匯出函式（以正規表達式遮罩任何 `ApiKey`、`Bearer`、`x-goog-api-key` 字串後產生可複製的純文字除錯包）。

---

#### 5. Presentation 層：Jetpack Compose UI 與 ViewModels

##### 5.1 `app/src/main/java/com/rabang/vitals/presentation/theme/Theme.kt` & `Color.kt` (Create)
*   **Type / Scope**: Material 3 Visual Theme
*   **Proposed Changes**: 實作深炭黑底色搭配俐落白 V（*rabang*）焦點配色與清晰的狀態語意色（正常／警戒／需調整預約提醒）。

##### 5.2 `app/src/main/java/com/rabang/vitals/presentation/today/TodayScreen.kt` & `TodayViewModel.kt` (Create)
*   **Type / Scope**: Compose Screen & ViewModel
*   **Proposed Changes**: 實作前景自動同步觸發、睡眠就緒閘門卡（附重新整理與「略過睡眠先評估」出口）、恢復分數與「偷懶 vs. 真正疲勞」歸因展開卡、晨間 2 題主觀填報卡、未標記重訓 10 秒快標卡（自動依當日計畫預選肌群＋RPE 滑桿），以及今日計畫完成勾選。

##### 5.3 `app/src/main/java/com/rabang/vitals/presentation/plan/PlanScreen.kt` & `PlanViewModel.kt` (Create)
*   **Type / Scope**: Compose Screen & ViewModel
*   **Proposed Changes**: 實作未來 4 天 `Plan` 時間軸（明確標示「自行預約」與「AI 核准」）、新增預約運動／休息日對話框、單筆取消或點擊完成，以及「手動重新評估」快速跳轉按鈕。

##### 5.4 `app/src/main/java/com/rabang/vitals/presentation/coach/CoachScreen.kt` & `CoachViewModel.kt` (Create)
*   **Type / Scope**: Compose Screen & ViewModel
*   **Proposed Changes**: 實作當日多輪對話氣泡流、一鍵發起今日評估按鈕、AI 回覆下方可逐項勾選核准的建議課表卡片（觸及 `USER_BOOKED` 項目時顯示橘色調整提醒標籤），以及網路／解析失敗時的友善降級重試列。

##### 5.5 `app/src/main/java/com/rabang/vitals/presentation/settings/SettingsScreen.kt` & `DebugScreen.kt` & `SettingsViewModel.kt` (Create)
*   **Type / Scope**: Compose Screens & ViewModel
*   **Proposed Changes**: 管理 Garmin 與 Gemini API Key（含免費層隱私與對話文字風險提醒）、個人參數（性別、`HR_max`、階段目標、Gemini 模型名稱）、「開始 28 天回填」與「由本地原始資料重算」按鈕，以及 14 天 `diagnostic_events` 檢視與去敏複製按鈕。

---

#### 6. 測試套件與專案文件

##### 6.1 `app/src/test/java/com/rabang/vitals/domain/analytics/*Test.kt` (Create)
*   **Type / Scope**: Pure Kotlin Unit Tests (`BaselineCalculatorTest`, `RecoveryScoreCalculatorTest`, `LoadAndAcwrCalculatorTest`, `MuscleFatigueLedgerCalculatorTest`, `ReadinessClassifierTest`)
*   **Proposed Changes**: 覆蓋 `MAD == 0` 整數 RHR、`[-3, +3]` z-score 裁切、`< 7` 天暖機期、缺值 1/3、2/3、0/3 權重重分配、Banister TRIMP 男女係數與 Foster sRPE 備援、ACWR `< 14` 天與低慢性負荷防護、近 7 天肌群時間統計，以及「心理惰性 vs. 真實疲勞」歸因矩陣。

##### 6.2 `app/src/test/java/com/rabang/vitals/domain/coach/*Test.kt` & `data/remote/*Test.kt` (Create)
*   **Type / Scope**: De-identification, Validator & Fixture Parser Unit Tests (`ContextSnapshotBuilderTest`, `ProposalValidatorTest`, `GarminDtoMapperTest`, `GeminiRestCoachServiceTest`, `DiagnosticLoggerTest`)
*   **Proposed Changes**: 驗證快照零 PII／零 GPS 外洩、`USER_BOOKED` 觸碰偵測、Day-0 真實手錶 JSON 解析與異常格式容錯、Gemini 模擬 `429`/`500`/非法 JSON 降級行為，以及除錯包遮罩濾鏡零金鑰外洩。

##### 6.3 `README.md` (Create) & `plan.md` (Modify)
*   **Type / Scope**: Project Documentation
*   **Proposed Changes**:
    *   `README.md`：撰寫 *rabang* 命名由來、系統架構 Mermaid 圖、Day-0 Garmin Personal API Key 與 Gemini BYOK 設定教學、去識別化與免費層隱私聲明，以及本地測試指令。
    *   `plan.md`：於檔頭加上註記，指向本正式設計文件為權威規格，避免新舊規格並存造成混淆。

---

### Verification Plan

*   **Day-0 Live Contract Check**: 執行 `tools/garmin_day0_probe.sh`（帶入個人 Key）確認 6 類端點實際回應、欄位結構與 payload 體積均 `< 256 KB`，並更新去敏測試樣本至 `app/src/test/resources/fixtures/garmin/`。
*   **Compilation & Build**: `./gradlew :app:assembleDebug` 零錯誤產出可安裝 APK。
*   **Unit & Fixture Tests**: `./gradlew :app:testDebugUnitTest` 全數通過。
*   **Test Coverage Requirement**: `domain/analytics/` 與 `domain/coach/`（含去識別化與提案驗證器）達 **>= 90% branch coverage**；`GarminDtoMapper` 與 `DiagnosticLogger` 達 **>= 85% branch coverage**。
*   **Static Analysis & Linting**: `./gradlew :app:lintDebug` 無嚴重安全或棄用 API 警告（確認零 `security-crypto` 與零硬編碼金鑰）。
*   **14-Day Real-World Trial Verification（實機手動驗收）**:
    1. 首次輸入金鑰完成 28 天回填，驗證無崩潰且 `raw_garmin_payloads` 封存完整。
    2. 連續 14 天執行日常前景同步（記錄耗時 `<= 15s`）、重訓 10 秒快標與「偷懶 vs. 真正疲勞」對話評估。
    3. 實測關閉網路與輸入錯誤 Gemini Key 時 App 正常降級顯示本地指標與既有課表，並驗證複製出的除錯包不含任何明文金鑰。
    4. 第 14 天檢視目標達標率：猶豫日建議參考價值 `>= 80%`、核准課表完成率 `>= 70%`、崩潰次數 `= 0`。

--------------------------------------------------------------------------------

*Drafted with EGM*
