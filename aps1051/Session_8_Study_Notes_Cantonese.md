# APS1051: Portfolio Management under Real Market Constraints
## Session 8 Study Notes: Generative AI & LLMs in Financial Knowledge Engineering
### 課題：利用生成式 AI 與大型語言模型（LLM）將非結構化金融網站轉化為智能對話知識庫

---

### 課程核心概覽 (Core Philosophy)
在傳統金融資訊檢索中，投資者面對 CoinDesk、Cointelegraph、Benjamin Cowen (Into the Cryptoverse) 或 Heresy Financial 等大型網站或 YouTube 頻道時，通常只能「被動瀏覽」（Passive Browsing），在數千篇逐字稿（Transcripts）、影片與文章中大海撈針。

**Session 8 的核心目標**：
透過 Python 自動化抓取逐字稿，並利用現代大型語言模型（LLM）構建一個**五階段 Map-Reduce 資料管線（5-Phase Pipeline Network）**，將成千上萬篇非結構化、重複繁雜的文字資料，提煉成一本結構嚴謹、條理分明、類似書籍的知識匯編（**Compendium**）與未經證實主張清單（**Unverifiable Claims**）。最終，投資者可以像面對一位領域頂尖專家一樣，與整個平台的累積智慧進行深度、主動且具脈絡感的高效對話。

---

### Topic 1: 點解直接用 LLM 會失敗？（Direct Chat 的局限 vs. Program-Mediated 架構）

1. **直接對話（Direct Chat）的致命缺陷**：
   * **上下文視窗（Context Window）與記憶體上限**：一個 YouTube 頻道的數千部影片逐字稿往往包含數百萬甚至上千萬字。即使現今模型支援長文本，也無法一次過塞入成千上萬篇逐字稿，會引發 Token 耗盡、超時（Timeout）或極為昂貴的費用。
   * **單篇處理效率低**：手動每次 Copy & Paste 一篇逐字稿丟入 ChatGPT，完全無法規模化。
   * **垃圾進，垃圾出（GIGO - Garbage In, Garbage Out）**：原始口語演說充斥大量口水歌、重複贅述以及未經客觀檢驗的預測，若不經清洗整理，直接問 LLM 只會得到膚淺或混亂的回答。

2. **程式中介架構（Program-Mediated Interaction）**：
   * 由 Python 程式作為中介，在內部迴圈（Inner Loop）中自動發送大量 Prompt 呼叫 LLM API，反覆處理每篇逐字稿並儲存結構化輸出。
   * **LLM 在本課堂的雙重角色**：
     1. **Program Writer（架構師／程式員）**：LLM 負責為我們編寫這個多階段的 Python 資料管線程式。
     2. **Program Worker / Engine（產線工人）**：Python 程式在背景迴圈中呼叫 LLM API，執行批次提煉、去重與重組工作。

---

### Topic 2: 核心產出物規格（Deliverables: Compendium.md 與 Unverifiable Claims）

資料管線最終輸出兩個關鍵的 Markdown（`.md`）檔案：

1. **`compendium.md`（知識匯編巨著）**：
   * **點解採用 Markdown (`.md`)？**
     * 純文字格式，可用任何編輯器（VS Code、Notepad、Word）打開。
     * 使用井字號（`#` 主標題/章節、`##` 次標題/小節、`###` 分段/論點）表示層次結構，既方便人類閱讀，亦極之適合機器與 LLM 進行語義解析。
   * 這不是簡單的摘要集合，而是一本結構完整的「虛擬專著」，徹底去除重複內容，整合各時期觀點演變。

2. **`unverifiable_claims.md`（未經證實主張清單）**：
   * 自動抽取演說者提及的極端預測、爭議性數據或無法從現有模型內部知識驗證的言論。
   * 記錄出處（Speech Reference）、質疑理由，方便日後以聯網搜尋（Web Search）進行事實查核（Fact-Checking）。

---

### Topic 3: 知識庫與書籍的結構映射哲學（Structural Hierarchy）

為了避免總結流於膚淺，課程設計了一套極其精確的「書籍結構映射模型」：

| 實體層級 (Hierarchy) | 書籍對應 (Book Mapping) | 定義與語法特徵 (Grammatical & Semantic Rule) | 實例 (Financial Example) |
| :--- | :--- | :--- | :--- |
| **Central Claim (CC)** | **Chapter（章節）** | 核心論點／大前提；**必須為完整主謂賓句子（Full Sentence with Subject-Verb-Object）**。 | *「央行過度擴張貨幣供應必然導致長期通脹與金融系統脆弱性。」* |
| **Theme (CT)** | **Section（小節）** | 具體主題／範疇；**必須為名詞短語（Noun Phrase）**。具備 **Cross-Cutting（跨章節）** 特性，同一個 Theme 可同時出現在多個 Central Claims 之下。 | *「貨幣擴張與通脹預期（Monetary Expansion & Inflation）」* |
| **Argument** | **Subsection（分段）** | 支持該主張的具體邏輯推導與論證前提。 | *「過剩流動性推高資產價格而非實體投資...」* |
| **Evidence & Reliability** | **Footnote / Bullets（註腳／清單）** | 具體事實數據、實例支持，並標註真實性標籤。 | 標籤包括：`[Verified]`、`[Unverified]`、`[Disputed]`、`[Neutral]`。 |
| **Cross-Index** | **Index（書末索引）** | 主題與章節的交叉檢索目錄。 | 透過特定 Theme 反查所有涉及該主題的 Central Claims。 |

---

### Topic 4: 五階段 Map-Reduce 資料管線（5-Phase Pipeline Network）

借鏡巨量資料的 Map-Reduce 架構，將成千上萬篇逐字稿轉化為專著的五個步驟：

1. **Phase 1: Summarize（單篇結構化提煉 - Map 階段）**
   * LLM 逐篇讀取原始逐字稿（Raw Transcripts），提取出該篇的 Central Claims、Themes、Arguments、證據與爭議點。
   * 輸出為單篇結構化 JSON。這是最接近原始資料的一層。
2. **Phase 2: Master Inventory（總清單聚合 - Aggregation 階段）**
   * 將 Phase 1 產生的所有個別 JSON 匯合成一份總目錄清單（Master Inventory JSON），供後續全域分析。
3. **Phase 3: Canonical Discovery & Clustering（規範化發現與聚類 - 核心大腦階段）**
   * **去重（Deduplication）**：分析全域清單，消除相似表述，歸納出一組具代表性的**規範化核心主張（Canonical Central Claims, CC1, CC2...）**與**規範化主題（Canonical Themes, CT1, CT2...）**。
   * **標準化標籤**：將每篇演說歸類至特定的 CC 與 CT 之下，產生 `canonical.json`。
4. **Phase 4: Remap（重新映射與標準化改寫）**
   * 根據 `canonical.json` 的穩定標籤，將各篇摘要重新改寫，替換為統一名詞（例如將 "Fed" 統一替換為 "The Federal Reserve"），並按邏輯重新編排文句。
5. **Phase 5: Assembly（最終裝配 - Reduce 階段）**
   * 將 Phase 4 的資料按章節（CC）、小節（CT）聚合，合成流暢的章節文章，剔除重複證據，保留獨特論據，最終生成 `compendium.md` 與 `unverifiable_claims.md`。

> **斷點續傳機制（Checkpoints & Resumability）**：
> 每一階段都必須輸出中間檔案（Intermediate Checkpoints）。若程式在中途崩潰或 API 中斷，系統可以直接由上一個成功的 Checkpoint 恢復，無需從頭重新運行，極大節省時間與 API 費用。

---

### Topic 5: 宣告式提示詞工程（Declarative Prompting vs. Imperative Programming）

1. **指令式（Imperative） vs. 宣告式（Declarative）**：
   * **指令式（C++, Python, MATLAB）**：你必須清楚每一步的虛擬碼（Pseudocode），指導電腦 Step-by-Step「點樣做」（How to do it）。
   * **宣告式（SQL, Prolog）**：你只需精確陳述「目標產出物的狀態、事實與約束條件」（What the result must look like），由編譯器或 LLM 自行推導實作步驟。
2. **Prolog 邏輯編程與 LLM Prompt 的完美映射**：
   * **Facts（事實） $\longleftrightarrow$ Context（提示詞上下文）**：提供 Conda 環境清單（`conda_list.yml`）、輸入逐字稿樣例、輸出 Compendium 樣式模型。
   * **Rules（規則與約束） $\longleftrightarrow$ Instructions / Constraints**：設定章節數量規模、禁止聯網搜索（防止消耗過多 Token）、標籤格式規範。
   * **Query（目標查詢） $\longleftrightarrow$ Objective**：要求 LLM 扮演 Python 專家與金融分析師，寫出五階段管線程式碼。

---

### Topic 6: 實體關聯圖（ER Diagram）作為最嚴謹的提示詞規格

* 如果人類不懂得寫複雜管線的 Python 代碼，點樣可以確保 LLM 寫出的程式 100% 符合要求？
* **方法**：提供**實體關聯描述文件（Entity-Relationship Structural Description - ER Diagram）**。
* 以純文字精確描述：
  * **實體（Entities）**：Compendium, Chapter/Central Claim, Section/Theme, Argument, Evidence, Transcript。
  * **屬性（Attributes）**：ID, Title, Reliability Flag, Source Reference。
  * **基數與關聯（Cardinalities & Relationships）**：一對多（One-to-Many，如一個章節包含多個小節）、多對多（Many-to-Many，如一個主題跨越不同章節）。
* 當 Claude 讀取了這份嚴謹的 ER 規格後，便具備足夠的邏輯依據自行補全所有演算法實作細節。

---

### Topic 7: 工程架構與雙模型成本優化策略（Model Synergy & Cost Control）

在實際工業級量化金融與知識工程應用中，必須講求成本效益：

1. **Claude（如 Sonnet / Opus）**：
   * **定位**：**架構師（Architect & Programmer）**。
   * **職責**：擅長理解複雜的宣告式提示詞與 ER 規格，一次性為我們編寫並優化整個 5-Phase Python 資料管線腳本。
2. **DeepSeek API**：
   * **定位**：**產線工人（Worker / Extraction Engine）**。
   * **職責**：由於要對成百上千篇逐字稿進行多輪批次處理，DeepSeek 的 API 價格極為便宜（僅為頂級商用模型的零頭），負責在 Python 迴圈中被頻繁呼叫。
3. **關鍵 API 調校陷阱**：
   * **必須關閉 Extended Thinking / Reasoning 模式**：DeepSeek 的思考推理模式會產生海量思考 Token，導致成本暴增數倍。單純進行文字提取與分類時，必須關閉此模式以節省預算。
   * **安全規範**：API Key 必須存放於 `.env` 檔案中，透過 `python-dotenv` 讀取，嚴禁寫死在程式碼內。

---

### Topic 8: 規模估算經驗法則（Sizing Rules: Thin vs. Thick Compendium）

如何確保產出的 Compendium 內容扎實，既不流於過度簡化（Thin Compendium），亦不至於混亂失控？

1. **影片標題庫初篩法**：
   * 下載所有影片標題，存成 CSV 清單。
   * 將標題清單丟給 LLM 分析，快速估算出整個頻道大約涵蓋了多少個獨特主題（Themes，例如 20 個）。
2. **黃金比例推算經驗公式**：
   * **Central Claims 數量 $\approx$ Themes 數量 $\div$ 2**
   * *數學原理*：一個合格的 Central Claim 是一句完整的陳述句，通常連繫了兩個名詞短語（Themes）。因此主張數量約為主題數量的一半。
   * **全域佔比標準**：
     * Canonical Central Claims：約佔總演說篇數的 **6% – 8%**（例如 100 篇演說提煉出 6 至 8 個核心大章）。
     * Canonical Themes：約佔總演說篇數的 **12% – 16%**。
   * 若發現最終產出過於單薄，可在提示詞中主動提高 Target Counts。

---

### Topic 9: 評估與迭代循環（Evaluation Script & Clustering Metrics）

LLM 具有隨機性（Stochastic），相同 Prompt 每次生成的程式碼可能略有差異，因此需要建立自動化品質把關閉環：

```
[編寫宣告式 Prompt] 
       ↓
[Claude 生成 Python 管線程式 P1] 
       ↓
[DeepSeek 批次處理逐字稿] 
       ↓
[產出 Compendium 1] 
       ↓
[獨立評估腳本 (evaluate_compendium.py) 打分]
       ↓ (評分不理想，提供診斷反饋)
[Claude 重新調整程式碼 P2] 
       ↓
[最終收斂，獲得結構均衡的優質 Compendium]
```

**自動化評估指標（Clustering Metrics）**：
1. **Theme Distinctness（主題獨立性）**：主題之間是否有足夠區隔，避免同義反覆。
2. **Theme Sharing & Cross-Indexing（主題共享度）**：衡量主題是否自然跨越不同章節，反映知識的連貫性。
3. **Claim Usage Balance（章節篇幅平衡度）**：確保各章節分佈平均，避免出現某章僅有一句、另一章篇幅過巨的失衡狀況。
4. **Density / Thickness（內容厚實度）**：檢驗論據與事實支撐是否充分。

---

### Topic 10: 實際工程風險與排錯方案（Real-World Engineering Challenges）

1. **誤差傳播與幻覺（Error Compounding）**：
   * **風險**：Phase 1 產生的摘要如果有誤，下游階段只讀取摘要，會導致錯誤滾雪球。
   * **進階對策**：引入 **RAG（Retrieval-Augmented Generation，檢索增強生成）**，在後續生成時隨時回溯校對原始逐字稿（進階選做項目）。
2. **模型審查機制（API Censorship / Moderation）**：
   * **現象**：DeepSeek 在處理特定財經陰謀論頻道（如 Heresy Financial）時，若文中同時出現「聯儲局（Federal Reserve）」與「操控（Manipulation）」等敏感字眼，模型可能直接跳過不予總結。
   * **應對**：此屬模型內容審查機制，遇到跳過情況無須驚慌，非程式邏輯 Bug。
3. **YouTube 抓取頻率限制（Rate Limiting & 429 IP Ban）**：
   * **風險**：YouTube 嚴禁短時間內高頻批量下載逐字稿，會觸發 429 錯誤或封鎖 IP 長達 24 小時。
   * **應對**：
     * 在 Python 抓取腳本中加入隨機延遲（`time.sleep`）。
     * 若不幸被封，使用 VPN 切換 IP 重新以較慢速度下載。
4. **先導試驗原則（Pilot Testing）**：
   * **切忌一開始就跑 200 部影片**（耗時且燒錢）。
   * **標準作業程序**：先抽樣 **10 至 20 篇**逐字稿進行端到端測試，確認資料管線與 JSON 解析完全無 Bug 後，才全量上線。

---

### Topic 11: 下游延伸應用與現代 Agent 工具生態

1. **個人專屬 24/7 金融智庫（Custom GPTs / Claude Projects）**：
   * 完成 `compendium.md` 後，可將其上傳至私人 Custom GPT 或 Claude Project。
   * 建立一個精通該頻道或網站全部知識的專屬問答機器人，甚至可以將機器人連結分享給他人使用，無需直接公開原始文檔。
   * 管線同時支援擴展至財務報表、Excel 試算表與研究報告。
2. **現代自主式 Coding Agent（如 Claude Code CLI）**：
   * 介紹現代 Agentic 工具的運作邏輯：賦予 Agent 專案目錄存取權限、終端機執行能力與自動修錯迴圈（Auto-mode），大幅解放工程師重複勞動。

---

### 課程重要行政提醒 (Logistics)
* **期末專案（Final Project）截止日期**：**12 月 16 日**。
* **Session 8 作業任務核心**：
  1. 選擇目標財經／加密貨幣頻道，利用 Python 下載逐字稿。
  2. 編寫包含 ER 規格與約束的宣告式 Prompt。
  3. 透過 Claude 生成 5-Phase Python 管線程式。
  4. 配置 DeepSeek API Key 運行批次處理，生成最終的 `compendium.md` 與 `unverifiable_claims.md`。
