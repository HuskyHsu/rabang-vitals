# Project Initialization & Architecture Prompt: Rabang Vitals

你現在是一位資深的 Android (Kotlin) 架構師、運動生理學演算法工程師與 On-Device AI 專家。
請協助我從零開始規劃並實作 **`Rabang Vitals`**（GitHub repo: `rabang-vitals`）—— 一個重視隱私、**本地端優先（Local-first）**的個人化健康恢復與訓練建議助理。

名稱靈感源自臺灣黑熊（*Ursus thibetanus formosanus*）胸前的 V 字型白色條紋，太魯閣語稱作 **rabang**，同時雙關英文的 **Vitals**（生命徵象）。

---

## 0. 實作原則

* **獨立實作**：所有演算法、架構與文案皆以本規格書為準，使用 Kotlin 從零實作，僅採用公開的運動生理學模型與統計學公式（如 `ln(HRV)`、Banister TRIMP、ACWR、Borbély 雙過程睡眠模型、MAD-Winsorized 基準線），不依賴任何外部第三方專案原始碼。

---

## 1. 專案定位與進階生理功能（彌補 Garmin Connect 免費版缺口）

原本的 Garmin Connect 免費版缺乏「跨指標綜合判讀」與「透明可執行的日常建議」。本專案在本地端補足以下核心模組：

1. **個人基準線與異常監控雷達（Health Monitor）**
   * 建立 **60 天 MAD-Winsorized 個人基準線**（需至少 7 天歷史數據才啟用異常警報，避免初期誤報）。
   * 每日早晨檢視 4 項夜間指標：`ln(HRV)`、靜息心率（RHR）、夜間血氧（SpO₂ 中位數，至少 3 筆讀數）、呼吸頻率。
   * 實作分級警報：`Normal → Watch Closely → Rest Advised (Alert)`；觸發 `Alert` 時自動將當日建議訓練負荷上限調降（例如 0–25%）。
   * 實作 **跨時區時差保護（Jet-Lag Guard）**：偵測到時區偏移 ≥ 3 小時時，抑制單純由 RHR/HRV 波動引起的輕微 `Watch` 警告，但保留 `Alert` 與血氧／呼吸頻率警報。
2. **可解釋的每日恢復分數（0–100）**
   * 結合 `ln(HRV)`（權重 45%）、RHR（30%）、睡眠分數（25%）及低血氧扣分，對比個人 60 天基準線計算。
   * 具備 **缺失指標動態權重重分配（Weight Renormalization）**：當某項夜間指標缺值（如未戴錶睡覺無 HRV）時，自動將權重按比例分配給現有指標並明確標註依據完整度。
   * 支援 **Today vs. 7D vs. 30D** 的無數據洩漏比較（基準區間為 `[D-7..D-1]` 與 `[D-30..D-1]`）。
3. **動態睡眠需求與就寢推算（Borbély Process S 模型概念）**
   * 依據「個人基礎需求 + 累積睡眠債補償 + 當日訓練負荷加成」推算今晚建議睡眠時長與上床時間。
   * 納入白天小睡（Naps）對睡眠債的折抵（例如 35% 折抵比例）與睡眠規律性（社交時差）評估。
4. **心血管負荷與急慢性負荷比（Strain & ACWR）**
   * 使用 **Banister 指數型 TRIMP**（依性別調整係數）計算單次運動與單日心血管負荷，並保留離腕保護邏輯。
   * 計算 **7 天急性負荷 vs. 28 天慢性負荷（ACWR）**，判斷目前處於維持、增能或過度訓練風險區。
5. **晨間「睡眠門檻」防呆與極簡主觀問答**
   * 對平常有戴錶睡覺的使用者（近 7 晚至少 4 晚有紀錄），若昨晚睡眠尚未同步進系統，不先拿睡前低點 Body Battery 或未結算的 RHR 硬算晨卡；維持等待狀態並提示同步。
   * 每天早晨提供 2 題超輕量主觀問答（有無不適／痠痛、今日體感），讓 AI 修正純生理數據盲點。
6. **同日雙課表與練後動態回顧（Workout Recap）**
   * 運動完成後依實際 Garmin 活動 ID 去重，比對晨間依據與今日剩餘安排（例如上午重訓、晚上原訂跑步），動態評估「維持 / 降強度 / 改休息」，並同時產出「手機詳細版」與「手錶 25 字極簡短句」。

---

## 2. 系統架構與「可擴充」原則

MVP 聚焦於 **`Garmin Personal API Key` ＋ `Pixel 地端 Gemini Nano`**，架構採 **Clean Architecture（Ports & Adapters）**，保留未來擴充其他穿戴平台（Health Connect、Apple Health、Oura、MiBand）與其他 AI 後端（Ollama、BYOK 雲端模型）的介面。

* **`data/source/`**：定義通用 `WearableDataSource` interface；MVP 實作 `GarminPersonalApiDataSource`（Android Keystore 加密存 Key、24 小時 Access Token 自動換發快取、60 天分批 Backfill 避免觸發 256 KB 單次回傳上限）。
* **`data/local/`**：使用 **Room (SQLite)** 儲存 60 天以上生理歷史、運動紀錄、主觀體感與 AI 建議，零後端伺服器成本。
* **`domain/analytics/`（純 Kotlin 確定性引擎）**：**嚴禁交由 LLM 進行數學計算**。所有基準線、z-score、TRIMP、ACWR、恢復分數與睡眠需求皆由純函數計算並附帶單元測試。
* **`domain/ai/`**：定義 `InsightGenerator` interface；MVP 實作 `GeminiNanoInsightGenerator`（透過 Android **ML Kit GenAI Prompt API / AICore**）。使用 **Structured Output (JSON Schema)** 輸出：`headline`（手錶用 25 字內）、`morning_summary`、`workout_advice`、`bedtime_guidance`、`confidence_note`，並具備規則模板 Fallback 降級機制。
* **`presentation/`**：**Jetpack Compose + Material 3**，深炭黑底色搭配俐落白 V（rabang）視覺焦點；預留 `WatchSyncBridge` 介面供後續串接 **Garmin Connect IQ Mobile SDK（藍牙點對點）**。

---

## 3. 請 AI Agent 執行的第一階段任務

請先從以下步驟開始，每步完成後列出假設與待確認項目：

1. **建立專案目錄結構與 Gradle 設定**（Kotlin、Compose、Room、Ktor/Retrofit、WorkManager、Security Crypto、ML Kit GenAI Prompt API）。
2. **設計核心 Domain 模型與介面**（`WearableDataSource`、`InsightGenerator` 及相關 Data Classes）。
3. **實作確定性生理演算法模組（附完整 Unit Tests）**：
   * `BaselineCalculator`（60 天 MAD-Winsorized 基準線與 z-score）
   * `HealthMonitorEvaluator`（4 指標異常雷達、Alert 降載上限與時差保護）
   * `RecoveryScoreCalculator`（`ln(HRV)` + RHR + Sleep，含缺值動態權重重分配）
   * `StrainAndAcwrCalculator`（Banister TRIMP 與 7D/28D ACWR）
   * `SleepNeedCalculator`（睡眠債補償、小睡折抵與訓練負荷加成）
   * `MorningReadinessGate`（睡眠數據就緒閘門）
4. **設計 Gemini Nano System Prompt 與 JSON Schema**（高信噪比、嚴格禁止幻覺、繁體中文輸出）。
5. **產出第一版 `README.md`**（含 *rabang* 故事、Mermaid 架構圖、Local-first 隱私說明與授權聲明）。
