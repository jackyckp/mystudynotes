# APS1051: Portfolio Management under Real Market Constraints
## Session 8 Study Notes: Generative AI & LLMs in Financial Knowledge Engineering

**Topic:** Transforming Unstructured Financial Websites & Video Platforms into Interactive Knowledge Bases using LLMs and a 5-Phase Map-Reduce Pipeline

---

### Core Philosophy & Objective
In traditional financial research, investors examining massive content platforms (e.g., CoinDesk, Cointelegraph, Benjamin Cowen's *Into the Cryptoverse*, or Heresy Financial) are limited to **passive browsing**—searching manually through thousands of articles, videos, and transcripts.

**Objective of Session 8:**  
Use Python to automatically scrape video/article transcripts and orchestrate modern Large Language Models (LLMs) through a **5-Phase Map-Reduce Data Pipeline**. This transforms thousands of unstructured, repetitive transcripts into a logically structured, book-like knowledge base (**`compendium.md`**) paired with a fact-checking audit log (**`unverifiable_claims.md`**), turning passive browsing into an interactive, context-aware dialogue without hallucination.

---

### Topic 1: Why Direct LLM Chat Fails (Program-Mediated Architecture)

1. **Limitations of Direct Chat:**
   * **Context Window & Cost Ceilings:** A single financial YouTube channel with thousands of videos contains millions of words. Passing all raw transcripts directly into a single prompt exceeds context limits, causes timeouts, or incurs prohibitive API costs.
   * **Unscalable Manual Processing:** Copying and pasting transcripts one by one into a web interface is impossible at scale.
   * **Garbage In, Garbage Out (GIGO):** Raw spoken commentary contains filler, repetition, and unverified predictions. Querying uncleaned transcripts produces shallow or inconsistent responses.

2. **Program-Mediated Interaction:**
   * A Python script acts as the orchestration layer, running an internal loop (`for` loop) that dispatches structured API calls across every transcript and saves intermediate JSON outputs.
   * **Dual Role of LLMs:**
     1. **Architect / Programmer:** An advanced LLM (e.g., Claude) writes the multi-phase Python pipeline script from declarative specifications.
     2. **Worker / Extraction Engine:** A cost-efficient LLM API (e.g., DeepSeek) executes batch extraction, clustering, and synthesis inside the Python loop.

---

### Topic 2: Core Pipeline Deliverables (`compendium.md` & `unverifiable_claims.md`)

1. **`compendium.md` (The Structured Knowledge Base):**
   * **Why Markdown (`.md`)?** Plain-text format readable in any editor (VS Code, Notepad, Word) while using `#`, `##`, and `###` hierarchy markers that both humans and LLMs parse cleanly for semantic retrieval.
   * Functions as a coherent, book-like synthesis that eliminates cross-video repetition and integrates how the speaker's arguments evolved over time.

2. **`unverifiable_claims.md` (Audit & Fact-Checking Ledger):**
   * Automatically isolates extreme forecasts, controversial claims, or empirical statements that cannot be verified from the model's internal knowledge.
   * Logs the exact source reference (`Speech Reference`) and reason for flagging, enabling targeted downstream verification (e.g., via web search).

---

### Topic 3: Structural Hierarchy & Book-Mapping Model

To prevent shallow summarization, the pipeline enforces a strict grammatical and structural mapping between extracted entities and a book layout:

| Entity Hierarchy | Book Mapping | Grammatical & Semantic Rule | Financial Example |
| :--- | :--- | :--- | :--- |
| **Central Claim (CC)** | **Chapter** | Core thesis or premise; **must be a complete Subject-Verb-Object sentence**. | *"Excessive central bank monetary expansion inevitably drives long-term inflation and systemic fragility."* |
| **Theme (CT)** | **Section** | Specific topic or domain; **must be a Noun Phrase**. **Cross-cutting**: a single Theme can appear across multiple Chapters. | *"Monetary Expansion & Inflation Expectations"* |
| **Argument** | **Subsection** | Logical reasoning and supporting premises behind the claim. | *"Excess liquidity inflates asset prices rather than real capital investment..."* |
| **Evidence & Reliability** | **Footnote / Bullets** | Concrete data points or historical examples, tagged with verification status. | Reliability tags: `[Verified]`, `[Unverified]`, `[Disputed]`, `[Neutral]`. |
| **Cross-Index** | **Index** | Cross-referenced directory linking Themes back to Chapters. | Lookup every Central Claim touching a specific Theme. |

---

### Topic 4: The 5-Phase Map-Reduce Data Pipeline

Inspired by Map-Reduce distributed processing, the pipeline converts thousands of transcripts into a structured compendium in five sequential stages:

1. **Phase 1: Summarize (Map Stage)**
   * Reads each raw transcript individually and extracts its local Central Claims, Themes, Arguments, Evidence, and unverified claims.
   * Outputs one structured JSON file per transcript.
2. **Phase 2: Master Inventory (Aggregation Stage)**
   * Consolidates all individual Phase 1 JSON files into a single `master_inventory.json` index for global analysis.
3. **Phase 3: Canonical Discovery & Clustering (Global Synthesis)**
   * **Deduplication:** Analyzes the global inventory to merge overlapping phrasings into a standardized set of **Canonical Central Claims (`CC1`, `CC2`, ...)** and **Canonical Themes (`CT1`, `CT2`, ...)**.
   * Assigns every transcript's arguments to these canonical IDs, outputting `canonical.json`.
4. **Phase 4: Remap (Terminology Normalization)**
   * Rewrites individual summaries using the canonical taxonomy and enforces consistent terminology (e.g., standardizing `"Fed"` $\to$ `"The Federal Reserve"`).
5. **Phase 5: Assembly (Reduce Stage)**
   * Groups Phase 4 outputs by Chapter (`CC`) and Section (`CT`), synthesizes fluent prose, removes duplicate evidence while preserving unique arguments, and writes `compendium.md` and `unverifiable_claims.md`.

> **Checkpoints & Resumability:**  
> Each phase writes intermediate checkpoint files to disk. If an API error or network drop occurs mid-run, execution resumes from the last completed checkpoint without re-paying for earlier API calls.

---

### Topic 5: Declarative Prompting vs. Imperative Programming

1. **Imperative vs. Declarative Paradigm:**
   * **Imperative (Python, C++, MATLAB):** Specifies step-by-step *how* the computer executes an algorithm (pseudocode, loops, variable state).
   * **Declarative (SQL, Prolog):** Specifies *what* the desired end state, constraints, and relationships must satisfy, letting the engine/LLM derive the implementation.
2. **Mapping Prolog Logic to LLM Prompts:**
   * **Facts $\longleftrightarrow$ Context:** Provide environment specs (`conda_list.yml`), sample raw transcripts, and an example target compendium format.
   * **Rules & Constraints $\longleftrightarrow$ Instructions:** Specify target chapter counts, prohibit web search (to save tokens), and enforce JSON schemas and reliability tags.
   * **Query $\longleftrightarrow$ Objective:** Instruct the LLM to act as a Python engineer and financial analyst to generate the 5-phase pipeline script.

---

### Topic 6: Entity-Relationship (ER) Specifications as Prompt Contracts

* Even without writing complex pipeline logic by hand, an engineer can guarantee accurate LLM code generation by providing a formal **Entity-Relationship (ER) Structural Description**.
* Explicitly defines:
  * **Entities:** `Compendium`, `Chapter / Central Claim`, `Section / Theme`, `Argument`, `Evidence`, `Transcript`.
  * **Attributes:** `ID`, `Title`, `Reliability Flag`, `Source Reference`.
  * **Cardinalities:** One-to-Many (one Chapter contains multiple Arguments) and Many-to-Many (one Theme spans multiple Chapters).
* Providing a rigorous ER spec gives the architect LLM unambiguous constraints to implement data structures, JSON parsing, and cross-indexing cleanly.

---

### Topic 7: Dual-Model Engineering Synergy & Cost Optimization

Production financial knowledge pipelines balance reasoning quality against batch API cost:

1. **Architect Model (e.g., Claude Sonnet / Opus):**
   * **Role:** System Architect & Code Generator.
   * **Task:** Interprets declarative prompts and ER specifications to write and debug the complete 5-phase Python script.
2. **Worker Model (e.g., DeepSeek API):**
   * **Role:** High-Volume Extraction Engine.
   * **Task:** Called inside the Python loop across hundreds or thousands of transcripts at a fraction of frontier-model cost.
3. **Critical Cost & Security Rules:**
   * **Disable Extended Thinking / Reasoning Mode:** For routine summarization and JSON tagging, reasoning tokens inflate costs several-fold without improving extraction quality; keep reasoning mode off.
   * **Credential Hygiene:** Store API keys in `.env` files loaded via `python-dotenv`; never hardcode keys into source scripts.

---

### Topic 8: Sizing Rules (Avoiding Thin vs. Bloated Compendiums)

To prevent the output from becoming either overly brief ("thin compendium") or fragmented:

1. **Title-First Estimation:** Download all video titles into a CSV and ask an LLM to estimate the approximate number of distinct macro themes (e.g., 20 Themes).
2. **Golden Ratio Heuristic:**
   * **$\text{Central Claims} \approx \text{Themes} \div 2$**  
     *(Logic: A well-formed Central Claim is a complete SVO sentence typically linking two noun-phrase Themes.)*
   * **Global Corpus Ratios:**
     * Canonical Central Claims $\approx 6\% - 8\%$ of total transcript count (e.g., 6–8 Chapters from 100 videos).
     * Canonical Themes $\approx 12\% - 16\%$ of total transcript count.
   * Explicitly specify target counts in the prompt if initial outputs are too sparse.

---

### Topic 9: Automated Evaluation & Iterative Feedback Loop

Because LLM outputs are stochastic, quality control requires a closed evaluation loop:

```
[Write Declarative Prompt + ER Spec]
                ↓
[Architect LLM Generates Pipeline Script P1]
                ↓
[Worker LLM Processes Transcripts → Compendium 1]
                ↓
[Run Evaluation Script (evaluate_compendium.py)]
                ↓  (Diagnose structural imbalances)
[Refine Script P2 → Converge on Balanced Compendium]
```

**Automated Clustering Metrics:**
1. **Theme Distinctness:** Ensures Themes do not overlap semantically.
2. **Theme Sharing & Cross-Indexing:** Verifies Themes naturally span across multiple Chapters rather than clustering inside only one.
3. **Claim Usage Balance:** Checks that Chapters have balanced coverage (preventing one massive Chapter and several one-line Chapters).
4. **Density / Thickness:** Validates sufficient supporting evidence per argument.

---

### Topic 10: Real-World Engineering Risks & Troubleshooting

1. **Error Compounding & Hallucination:**
   * *Risk:* If Phase 1 omits nuance or misstates a fact, downstream phases only see Phase 1 summaries and amplify the error.
   * *Mitigation:* Integrate **Retrieval-Augmented Generation (RAG)** to verify final claims directly against raw transcript chunks.
2. **API Content Moderation / Censorship:**
   * *Phenomenon:* Certain APIs (e.g., DeepSeek) may silently refuse or skip transcripts containing sensitive terms (e.g., `"Federal Reserve"` paired with `"manipulation"`). Handle skipped items gracefully in `try/except` blocks rather than crashing the batch.
3. **YouTube Scraping Rate Limits (HTTP 429 IP Bans):**
   * *Risk:* Bulk-fetching hundreds of transcripts without pacing triggers 24-hour IP blocks.
   * *Mitigation:* Insert randomized delays (`time.sleep`) between requests and cache fetched transcripts locally (`transcripts/`).
4. **Pilot Testing Discipline:**
   * Never launch a full 200+ video run immediately. Always validate end-to-end JSON parsing, checkpoints, and cost on a **10–20 transcript pilot sample** first.

---

### Topic 11: Downstream Applications & Agentic Workflows

1. **Private 24/7 Research Assistant (Custom GPTs / Claude Projects):**
   * Upload `compendium.md` to a private Custom GPT or Claude Project to create a specialized analyst grounded strictly in the curated knowledge base—shareable with team members without exposing raw scraping scripts.
   * The exact same 5-phase architecture extends directly to SEC filings, earnings call transcripts, and corporate financial reports.
2. **Autonomous Coding Agents:**
   * Demonstrates how giving an agent directory access, terminal execution, and an iterative test loop automates pipeline debugging and evaluation.
