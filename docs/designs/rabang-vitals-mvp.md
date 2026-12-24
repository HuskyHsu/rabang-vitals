# Rabang Vitals — 概念簡報與定案規格（Brainstorm RFC）

* **Author:** shihchi
* **Date:** 2026-12-24

## Overview

**Rabang Vitals** 是一款單人自用、無後端伺服器的 Android（Kotlin / Jetpack Compose / Room）個人健康恢復與動態訓練虛擬教練 App。

系統透過官方 **Garmin Connect Personal API**（`personal.connectapi.garmin.com`）的 JSON 摘要端點拉取個人生理、體重體脂與活動數據，先由**純 Kotlin 確定性引擎**依據公開運動生理學與統計公式計算個人基準線、每日恢復分數、心血管負荷（TRIMP / ACWR）與近 7 天肌群／RPE 疲勞帳本（重訓於 App 內以極簡方式手動標記肌群與 RPE）。

系統採「**前景同步＋手動刷新**」為主路徑（不依賴背景輪詢）；昨晚睡眠同步完成後，結合階段訓練目標（如增重）、可事前設定／因雨取消的固定週間單車通勤與晨間 2 題主觀體感，透過**雲端 Gemini API（BYOK）**提供多輪對話式虛擬教練，產出未來 3–4 天動態課表建議。

核心狀態原則為**「計畫（Plan）」與「實際（Actual）」嚴格分離**：每日復盤與生理負荷計算只採用實際完成的運動紀錄；AI 在對話中提出的建議課表由使用者**逐項挑選核准**後才納入計畫清單，完成後直接於課表卡片點擊完成即可。

第一版（MVP）目標是**盡快上線進行個人兩週實測**，驗證每天同步 Garmin 數據與 Gemini 多輪教練所產出的 3–4 天課表是否真的具實用性與執行率。

---

## Analysis

經六個視角（架構設計、實作細節、反方與 YAGNI、理解清晰度、實作就緒度、結構與維護性）交叉審查，並經作者逐項拍板收斂後，各項關鍵風險與對策如下：

### 1. 資料擷取與 Garmin FIT SDK 取捨（B1 / B4 / M2 / M5 / N1）
* **放棄 `.FIT` 二進位解析與 FIT SDK**：Garmin 官方 FIT SDK（`developer.garmin.com/fit/get-the-sdk/`）的 Java SDK 可解析二進位 `.FIT` 檔（含逐秒心率與重訓 `set` 訊息），但會引入龐大舊式 JAR、額外下載解壓流程，且手錶自動辨識重訓動作雜訊高。MVP 改採**純 JSON 摘要端點＋App 內 10 秒手動標記重訓肌群與 RPE**，保留未來視需要再擴充 FIT SDK 的空間。
* **Day-0 API 契約實測**：進入資料表設計前，先用個人 API Key 實際打過 `hrv`、`sleep`、`dailyHeartRate`、`activities`、`bodyBattery`、`weight` 端點，確認實際手錶欄位並存下樣本，避開 256 KB 隱性 `HTTP 500` 與 31 天查詢上限。
* **初始回填範圍（2–4 週輕量回填）**：
  * 身體生理資訊（HRV、RHR、睡眠、體重）初始自動回填 **2–4 週（預設 28 天）**，後續隨日常使用於本地 Room DB 自然累積至 60 天基準線。
  * 運動活動以**單次輕量查詢**回填近 **2–4 週（預設 28 天）活動摘要 JSON**（`activitylist-service` 單次請求），**不強迫使用者回溯補標歷史肌群**，僅用於初始化 ACWR 慢性負荷基準並讓 AI 教練從實測第一天起掌握近期訓練脈絡。
* **同步觸發與原始封存**：以 App 開啟前景同步＋手動「重新整理」按鈕為主路徑，不強制實作 WorkManager 背景輪詢；保留「睡眠尚未同步」提示與略過出口。所有回傳 JSON 封存於 `raw_garmin_payloads`（約 2–5 MB），衍生指標標註 `engine_version`，支援改公式後離線重算。Bearer Token 於 23 小時主動換發，Key 過期時顯示前往設定更換的提示卡。

### 2. 雲端 Gemini 隱私、去識別化與通訊架構（B2 / M1 / M3 / M6）
* **去識別化與 Free Tier 提醒（不硬擋）**：設定頁清楚提醒使用者 Google AI Studio 免費層條款允許將提示詞用於模型改善（並建議付費層，單人 Gemini 2.5 Flash 約 USD 0.60–1.50／月），但不封鎖免費層 Key。系統在送出確定性上下文快照前一律執行**結構化去識別化**（剔除姓名、Garmin 帳號 ID、GPS 座標／路線名稱、確切地址與非必要精確時間戳，僅保留相對日期、星期、生理指標、肌群標籤與通用運動類別）。同時提醒使用者：若使用免費層，**多輪對話中自行輸入的自由文字不會被自動去識別化**，應避免輸入個資或醫療病史。
* **現代化 Android 依賴**：捨棄 [plan.md](../../plan.md#L58) 中已棄用的 `androidx.security:security-crypto` 與獨立版 Android Gemini SDK；改採 **Jetpack DataStore + Google Tink** 加密儲存 API Key，並用 **Ktor Client / OkHttp 直接呼叫 Gemini REST API**（零 Firebase 依賴）。
* **`CoachService` 與上下文控制**：以 `CoachService` 取代原本單次摘要的 `InsightGenerator`，每輪透過 Structured JSON Output 回傳 `{ reply, suggested_items }`。對話串以單日（或 24 小時）切分、保留近 10–12 輪，每輪注入精簡確定性快照（約 1,200–2,000 tokens）；離線或 API 失敗時正常顯示本地指標與既有課表。

### 3. 「計畫 vs. 實際」嚴格分離與彈性挑選提案（B3 / M7）
* **雙表分離架構**：
  * **實際紀錄（Actual）**：Garmin 同步進來的真實活動＋使用者事後 10 秒補標的肌群與 RPE。**每日復盤、TRIMP、ACWR 與 7 天肌群帳本一律只讀 Actual**，徹底根除「預定單車通勤與實際騎乘重複計算負荷」的問題。
  * **計畫課表（Plan）**：使用者核准納入的未來 3–4 天建議課表、手動排程、休息日與預定週間單車通勤（僅作為未來負荷預估與排程參考）。完成後直接點擊課表卡片上的「完成」標記即可。
* **逐項挑選核准與寬鬆過期機制**：AI 產出的建議運動事件以獨立建議卡片呈現，使用者可**自由勾選／挑選**其中幾項核准納入計畫清單（未選的即忽略）。提案即使過期也不強鎖流程，使用者保有彈性，待隔天或點擊「手動重新評估」時再依最新實際紀錄與現行計畫重排即可。
* **防呆與鎖定提醒**：手動課表、休息日與預定單車通勤不會被 AI 自動覆蓋；若 AI 建議改動或跳過上述項目（例如近 3 天已有下半身重訓與長跑、建議明日暫停單車通勤），須於建議卡片上標註明確的調整提醒，由使用者勾選核准才生效。
* **10 秒重訓補標**：首頁針對新同步的重訓活動直接顯示預填肌群籌碼（依當日計畫推測）與 RPE 1–10 滑桿；肌群固定為 7–8 大類（股四頭／臀、腿後／小腿、胸、背、肩、手臂、核心、有氧系統性負荷），只計算客觀統計（距上次小時數、7 天次數、RPE 加權負荷）。

### 4. 確定性數學公式與防護（B5 / N2 / N3）
* **有據可循的公開公式＋邊界防護**：
  * **MAD-Winsorized 基準線**：採用標準係數 `1.4826 * MAD`，強制設定離散度下限 `sigma = max(1.4826 * MAD, minDispersionFloor)`（防止整數 RHR 出現 `MAD == 0` 除零），並將 z-score 裁切於 `[-3.0, +3.0]`。至少累積 7 天生理資料才啟用異常標記。
  * **每日恢復分數（0–100）**：`ln(HRV)` 45%、RHR 30%、Sleep Score 25%，支援缺值動態權重重分配；全部缺值（`0/3`）時回傳 `INSUFFICIENT_DATA` 而非 0 分（註記 Garmin `sleepScore` 內部與 HRV 的輕微共線性）。
  * **心血管負荷（TRIMP & ACWR）**：以公開 Banister 指數型 TRIMP 搭配個人設定的性別係數與 `HR_max`（使用活動摘要 `averageHR`），無心率活動改用公開 Foster sRPE（`時長 * RPE`）備援。ACWR 採用 EWMA（或明確滾動平均），須滿 14 天活動紀錄且慢性負荷高於下限才啟用，避免停練除零爆衝。
  * **異常標記簡化**：MVP 暫緩呼吸頻率與 SpO₂ 扣分，僅保留 `ln(HRV)` 與 RHR 的簡易 z-score 異常標記提供給 AI 參考。
* **可觀測性與語言契約（M4 / N3）**：新增 14 天保留期的 `diagnostic_events` 表與 Debug 頁面（記錄 Garmin 同步狀態、AI 輸入快照、原始回應、Token 與錯誤，支援遮罩金鑰後一鍵複製）。UI 與 AI 教練一律使用繁體中文（`zh-TW`），JSON Key、列舉與程式碼識別字一律使用英文。

---

## Goals vs. Non-Goals

* **In-Scope Goals（MVP 兩週實測範圍）：**
  * Garmin Connect Personal API（純 JSON 摘要）認證、2–4 週身體資訊與單次輕量活動摘要 JSON 回填（歷史活動不強迫補標肌群）、`raw_garmin_payloads` 原始封存與前景手動同步。
  * DataStore + Google Tink 金鑰管理與直接 Ktor/OkHttp 呼叫雲端 Gemini REST API（含免費層隱私提醒與結構化去識別化）。
  * 純 Kotlin 確定性引擎：MAD-Winsorized 基準線（含 `MAD == 0` 防護）、可解釋恢復分數（含缺值重分配）、Banister TRIMP ＋ Foster sRPE 備援、ACWR（含冷啟動保護）與 7 天肌群／RPE 客觀帳本。
  * 嚴格分離的「計畫（Plan）」與「實際（Actual）」資料模型：階段目標設定、可開關週間單車通勤、手動課表／休息日、晨間 2 題主觀體感、10 秒重訓肌群／RPE 補標、課表卡片「完成」標記。
  * 雲端 Gemini 多輪對話式虛擬教練：產出未來 3–4 天課表建議，支援**逐項挑選核准**納入計畫與手動觸發重新評估。
  * 應用程式內除錯與稽核日誌（`diagnostic_events`）。

* **Out-of-Scope Non-Goals（明確排除或延後）：**
  * 飲食追蹤（MyFitnessPal CSV 匯入、餐食照片紀錄、AI Vision 熱量估算）。
  * 地端 Gemini Nano / ML Kit GenAI Prompt API 整合。
  * Garmin FIT SDK 與二進位 `.FIT` 檔下載／動作組數解析。
  * Borbély 睡眠債／就寢推算（`SleepNeedCalculator`）、Today/7D/30D 趨勢圖表、WorkManager 強制背景睡眠輪詢。
  * 邊緣生理防呆：跨時區時差保護（Jet-Lag Guard）、SpO₂ ≥ 3 讀數中位數與扣分、呼吸頻率雷達、白天小睡 35% 折抵、社交時差、同日練後自動背景重評。
  * Garmin Connect IQ 手錶 25 字同步（`WatchSyncBridge`）。
  * 多用戶後端與其他穿戴平台實作（Health Connect、Apple Health、Oura、MiBand；僅保留精簡介面層）。

---

## Key Decisions & Staging for Next Steps

### 已拍板決策（帶入 `/egm-draft`）
1. **捨棄 FIT SDK 與 `.FIT` 解析**：MVP 純讀 JSON 摘要，重訓於 App 內手動標記肌群與 RPE。
2. **初始回填採「2–4 週身體資訊＋單次輕量 2–4 週活動摘要 JSON」**：生理基準線隨使用自然累積至 60 天；歷史活動摘要僅單次拉取供 ACWR 與第一週教練脈絡使用，不強迫回溯補標肌群。
3. **Gemini BYOK 隱私採「設定頁提醒＋結構化去識別化」**：不強制鎖死免費層，但嚴格去識別化結構化 payload 並告知自由對話文字風險；使用 Ktor/OkHttp 直接呼叫 REST API（無 Firebase），金鑰以 DataStore + Tink 加密儲存。
4. **「計畫（Plan）」與「實際（Actual）」嚴格分離**：每日復盤與所有生理負荷計算只看實際完成的運動；未來課表由 AI 提案後讓使用者**逐項挑選核准**納入，完成後直接點選卡片完成；提案過期不強鎖，下次手動或隔日重評即可。
5. **同步與 MVP 瘦身**：以前景同步＋手動刷新為主路徑，暫緩 `SleepNeedCalculator`、7D/30D 趨勢圖、WorkManager 背景輪詢、呼吸頻率與 SpO₂ 扣分（保留 `ln(HRV)` 與 RHR 簡易異常標記）。
6. **確定性公式與可觀測性**：所有數學採公開標準公式（MAD-Winsorized＋下限防護、Banister TRIMP＋Foster sRPE、ACWR 冷啟動防護、7–8 固定肌群客觀帳本），加入 `raw_garmin_payloads` 與 `diagnostic_events` 兩張表，UI／教練採 `zh-TW`、JSON／程式碼採英文；實作資料表前先執行 Day-0 Garmin API 實測。
