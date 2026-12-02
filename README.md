# CYCUPICKAS｜AI 幫你監 — 中原選課課綱摘要與安全擴充套件

**把分散在課綱分頁的評分、先備知識與作業資訊整合至選課列表，並以離線規則解析與最小權限邊界保護學生隱私。**｜中原大學第四屆解決未來問題能力競賽季軍作品

> **定位與限制**：本作品為受控本機 Demo 原型（非校方正式選課系統，也不代選課）。目前僅於本機 `fake_selection_system.html` 運作，讀取預先驗證與整理的本地 `course_summaries.json`，執行期不呼叫外部 LLM API。

---

## 專案概述（Project Overview）

中原大學學生選課時，往往需要逐一點開每一門課的獨立課綱頁面，才能確認課程內容、評分比例、先備知識與報告／考試負擔。**CYCUPICKAS（AI 幫你監）**透過離線課綱抽取管線與 Chrome Manifest V3 擴充功能，直接在選課列表旁提供「一鍵展開摘要卡」、「最多 3 門課並列比較」與「免報告／免考試／免作業快速篩選」。

**設計原則**：

- **離線優先、零即時外連**：課綱擷取與解析全數於離線 Python 管線完成，瀏覽器擴充功能僅讀取本地打包 JSON。
- **確定性規則解析**：使用規則式解析與人工覆核（`manual_overrides.json`），不於選課當下依賴外部 LLM API。
- **最小權限邊界**：Chrome MV3 僅申請 `activeTab`，且 `content_scripts` 與 `web_accessible_resources` 嚴格限定本機 Demo 頁面。
- **誠實標示**：未解析到評分表格或課綱尚未解析之欄位，明確標示「尚未成功解析」，不以猜測填充。

---

## 研究背景與開發目的（Motivation & Purpose）

傳統大學選課介面只呈現課名、學分、教師與時間，學生若想評估學習負荷或先修條件，必須開啟大量分頁逐一比對，不僅耗時，也容易遺漏「有期末報告或特定先修要求」的關鍵資訊。

同時，若將選課頁面內容直接傳送給第三方雲端 AI 擴充功能，可能導致學號、已選課程與個人學習規劃外洩。因此本專案的目標是在**不回傳任何學生瀏覽紀錄與選課資料**的前提下，以離線前處理結合最小權限擴充套件，提供即時、可核對的選課決策輔助。

---

## 主要功能（Key Features）

| 功能 | 說明 | 狀態 |
|---|---|---|
| 課綱摘要卡注入 | 於課程列旁展開白話摘要、評分方式、先備知識與課程產出 | Implemented |
| 跨課程並列比較 | 支援同時將最多 3 門課程加入比較面板並排檢視 | Implemented |
| 條件快速篩選 | 一鍵篩選「沒報告」、「沒考試」、「沒作業」之課程 | Implemented |
| 離線課綱抽取管線 | `excel_to_course_seed` → URL 驗證 → HTML 解析 → JSON 驗證 | Implemented |
| 人工覆核機制 | 針對特殊格式課綱透過 `manual_overrides.json` 補齊並標記 | Implemented |
| 補充搜尋連結 | 產生公開 Google 搜尋連結供自行查詢評價（不爬任何評論網站） | Implemented |

---

## 沒有 CYCUPICKAS vs 有 CYCUPICKAS（Before vs After）

| 面向 | 沒有 CYCUPICKAS（傳統選課流程） | 有 CYCUPICKAS（本系統設計） |
|---|---|---|
| **課綱查閱效率** | 須逐一點開各門課課綱分頁，來回切換尋找評分與作業要求 | 在課程列表同頁一鍵展開結構化摘要卡，即時掌握重點 |
| **多課比較方式** | 靠人工記憶或另開 Excel／筆記抄寫比較 | 內建最多 3 門課程並列比較面板，評分與產出一目了然 |
| **篩選負擔條件** | 無法直接篩選「無期末考」或「無分組報告」的課程 | 一鍵套用「沒報告／沒考試／沒作業」快速篩選 |
| **資料隱私與外連** | 若使用一般雲端 AI 擴充功能，頁面 DOM 與選課資訊恐送往外部伺服器 | 執行期完全離線，僅讀取擴充套件內附 JSON，不上傳個人瀏覽與選課紀錄 |
| **權限與信任邊界** | 過度授權之擴充功能可存取所有網站 Cookie 與頁面資料 | Manifest V3 僅申請 `activeTab` 且限制本機受控網址 |

---

## 系統畫面（Screenshots）

> 以下截圖來自本機受控 Demo 頁與載入的 Chrome Extension（學號資訊已遮蔽）。

![課綱摘要卡](docs/screenshots/summary-card.jpg)

| 課程比較（最多 3 門） | 快速篩選「沒考試」的課 |
|---|---|
| ![課程比較](docs/screenshots/compare.jpg) | ![沒考試篩選](docs/screenshots/filter-no-exam.jpg) |

---

## 系統架構與流程設計（Architecture & Workflows）

### 系統與離線安全架構

![CYCUPICKAS 系統與離線安全架構](docs/diagrams/system-architecture.svg)

### 離線資料管線與選課輔助流程

![CYCUPICKAS 離線資料管線與選課輔助流程](docs/diagrams/core-workflow.svg)

---

## 資安與隱私防護設計（Security & Privacy Controls）

| 防護層面 | 實作機制與邊界 | 對應模組／檔案 |
|---|---|---|
| **Manifest V3 最小權限** | 僅申請 `activeTab`，不請求全域 `<all_urls>`、`cookies` 或 `storage` 遠端存取權限 | [`extension/manifest.json`](extension/manifest.json) |
| **受限注入與資源白名單** | `content_scripts` 僅於 `/fake_selection_system.html` 觸發；`web_accessible_resources` 僅開放兩份摘要 JSON | [`extension/manifest.json`](extension/manifest.json)、[`extension/content.js`](extension/content.js) |
| **離線資料來源驗證** | 抓取課綱前先透過 `verify_syllabus_urls.py` 檢查目標 URL 與回應格式，再執行解析與 `validate_course_summaries.py` 結構驗證 | [`tools/verify_syllabus_urls.py`](tools/verify_syllabus_urls.py)、[`tools/validate_course_summaries.py`](tools/validate_course_summaries.py) |
| **零外部 LLM 與零追蹤** | 執行期不呼叫 Gemini / OpenAI 等外部 API，不蒐集使用者點擊、學號或選課紀錄 | [`extension/content.js`](extension/content.js) |

> **已知限制**：目前僅於本機模擬選課頁驗證，尚未對接校方正式選課系統（避免未授權存取或干擾正式環境）；未成功解析之欄位依賴 `tools/manual_overrides.json` 人工補齊。詳見 [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md) 與 [`docs/PRIVACY.md`](docs/PRIVACY.md)。

---

## 快速開始（Quick Start）

### 1. 載入 Chrome Extension

1. 開啟 Chrome `chrome://extensions/`並開啟右上角「開發人員模式」。
2. 點選「載入未封裝項目」，選擇專案內的 `extension/` 資料夾。

### 2. 啟動本機 Demo 頁面

```bash
python -m http.server 8765    # 或 npm run serve
```

開啟 `http://localhost:8765/demo/fake_selection_system.html` 即可測試摘要卡、課程比較與快速篩選（若無法載入擴充功能，可開啟 `demo/integrated_backup.html` 檢視相同資料）。

### 3. 驗證與離線管線測試

```bash
python -m pytest tests/
```

---

## 專案文件（Documentation）

- [架構說明](docs/ARCHITECTURE.md) · [資料結構](docs/DATA_SCHEMA.md) · [隱私聲明](docs/PRIVACY.md)
- [已知限制](docs/LIMITATIONS.md) · [驗證計畫](docs/VERIFICATION_PLAN.md) · [使用指南](docs/USER_GUIDE.md)
