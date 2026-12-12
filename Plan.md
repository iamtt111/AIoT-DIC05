# AI Success Paths — 作業執行計畫

**期末專題：Personalized Weather Assistant Agent（個人化天氣助理 Agent）**  
**定位：AI Technique Selection and Literature-Driven System Refinement**  
文件用途：作業執行指南、AI 對話腳本與期末論文更新規格

## 1. 作業目標與要求

本次作業延續 DIC3 Project Proposal Refactor 與 DIC4 Overleaf Draft，透過 AI 技術探索與文獻分析，確認專題的技術選擇是否具有學術依據，並將研究成果融入期末論文

| 原始要求 | 執行內容 | 交付成果 |
|---|---|---|
| Identify which success path for AI techniques | 辨識主要與輔助 AI 發展路徑 | Success Path Analysis |
| Find potential techniques for you to use | 依專題問題探索與比較技術 | Technique Selection |
| Article summary table | 搜尋、閱讀、核對並比較文獻 | Article Summary Table |
| 對話 | 保留多輪探索與決策過程 | AI Conversation |
| Part of Intro / Related Work / Proposed Scheme | 將文獻結果融入論文 | 更新後的論文段落 |
| 資訊圖表 | 呈現技術、證據、研究問題與設計關聯 | Infographic |

## 2. 整體執行流程

![作業執行流程](images/01_workflow.png)

| 階段 | 工作 | 完成條件 |
|---|---|---|
| 01 | 辨識 Success Paths | 確認主要及輔助路徑與選擇理由 |
| 02 | 分析專題問題 | 列出現有架構、限制及需求 |
| 03 | 探索候選技術 | 建立問題與技術對應表 |
| 04 | 文獻研究 | 核對原始來源、方法與實驗 |
| 05 | 文獻摘要表 | 每篇文獻有可追溯的證據與適用性分析 |
| 06 | 技術篩選 | 決定採用、部分採用、延後或排除 |
| 07 | 論文重構 | 更新 Introduction、Related Work、Proposed Scheme 相關段落 |
| 08 | 資訊圖表與繳交 | 整理對話、論文、表格與圖檔 |

## 3. Step 1 — Identify AI Success Paths

Success Path 在此指 AI 技術的發展與應用方向，而非單一演算法。以下是本專題的工作分類，並非公認固定十大清單；若教師提供指定分類，應優先對應課堂版本

| AI Success Path | 重要技術 | 關聯性 |
|---|---|---|
| Large Language Models | Transformer、Instruction Tuning | 高 |
| Agentic AI | ReAct、Tool Calling、Planning | 高 |
| Personalized AI | User Modeling、Preference Learning | 高 |
| Knowledge-Augmented AI | RAG、Grounding | 高 |
| Trustworthy AI | Verification、Explainability | 高 |
| Predictive AI | LSTM、Time-Series Forecasting | 中 |
| Reinforcement Learning | DQN、PPO、Actor-Critic | 低 |
| Computer Vision | CNN、ViT | 低 |
| Multimodal AI | Vision-Language Models | 低 |
| Generative AI（此處特指影像生成等方向） | Diffusion、GAN | 低 |

### 建議選擇

- **主要路徑：LLM & Agentic AI** — 自然語言需求解析、工具呼叫、流程協調
- **輔助路徑：Personalized AI** — 個人偏好、耐受度與回饋
- **輔助路徑：Knowledge-Augmented AI** — 官方資料及領域知識的取得與引用
- **輔助路徑：Trustworthy AI** — 數值驗證、規則決策、證據追溯



## 4. Step 2–3 — Identify Problems & Potential Techniques

| 專題問題 | 候選技術 | 預期用途 |
|---|---|---|
| 非結構化行程輸入 | LLM、Structured Output | 提取地點、時間、活動需求 |
| 即時環境資料 | Tool Calling、API Grounding | 呼叫官方資料來源 |
| 異質資料整合 | Agent Workflow、Data Fusion | 時空對齊、單位及品質檢查 |
| 個人偏好記憶 | User Profiling、Long-Term Memory | 儲存已確認偏好 |
| 環境耐受度建模 | Personal Comfort Model、Preference Learning | 探索個人舒適度預測 |
| 回饋更新 | Bayesian Updating、Online Learning | 在資料充足時探索適應性更新 |
| 科學依據 | RAG、Knowledge Grounding | 檢索領域指引與引用來源 |
| 數值錯誤 | Rule-Based Engine、Output Validation | 將關鍵計算交由可驗證流程 |
| 建議解釋 | Evidence-Based Generation、Explainability | 呈現理由、來源、限制 |

### 初步優先順序（待文獻驗證）

| 優先級 | 技術 | 理由 |
|---|---|---|
| P1：建議採用 | LLM、Tool Calling、Structured Output、User Profiling、Rule-Based Reasoning、Validation | 支援現有架構，成本相對可控 |
| P2：進一步評估 | RAG、ReAct、Personal Comfort Model、Preference Learning、Bayesian Updating | 需確認資料需求、實際增益與限制 |
| P3：暫不採用 | DRL、Multi-Agent、自訓氣象預測模型 | 現階段缺乏明確必要性，成本較高 |

MCP 屬於工具整合協定，規則引擎與資料驗證屬於系統方法；不可全部宣稱為深度學習演算法。即時結構化氣象數值適合直接使用 API / SQL，RAG 則是非結構化領域知識的候選方案

## 5. Step 4 — Literature Review

建議選擇 8–12 篇文獻（規劃目標，非教師明定數量），兼顧基礎文獻與 2024–2026 年研究。可使用 Google Scholar、IEEE Xplore、ACM Digital Library、ScienceDirect、Semantic Scholar

| 主題 | 搜尋關鍵字 |
|---|---|
| Agentic AI | LLM agent tool use; ReAct; LLM task planning |
| Personalized AI | personalized LLM agents; user preference learning; personal comfort model; outdoor thermal comfort |
| Knowledge-Augmented AI | retrieval augmented generation; external knowledge grounding |
| Trustworthy AI | numerical reliability of LLMs; hallucination mitigation; rule-based LLM verification |

每篇文獻需核對作者、題名、年份、出版來源、DOI 或官方連結、實驗場景、比較基準、指標、結果與限制。區分作者明確承認的限制與自己的轉用分析。若無法取得全文，標記未核對，勿補造數據

### 前一輪對話提出的候選閱讀清單

以下僅為搜尋起點，**本文件未重新搜尋或逐篇核對全文**；不是正式引用清單，部分描述為檢索線索

| 候選文獻／檢索線索 | 方法 | 專題關聯與限制 |
|---|---|---|
| ReAct: Synergizing Reasoning and Acting in Language Models (2023) | Reasoning + Acting | 工具呼叫與任務規劃；不保證氣象數值正確 |
| Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (2020) | RAG | 領域知識檢索；仍需驗證檢索與生成內容 |
| Personal Comfort Models (2018，檢索線索) | 個人舒適度建模 | 個人溫度耐受度；需釐清室內外適用性 |
| Predicting Individuals' Thermal Preference (2018，檢索線索) | 監督學習、回饋 | 行後回饋；不可直接外推戶外效果 |
| Bayesian Meta-Learning for Personalized Thermal Comfort Modeling (2024，題名與年份待核對) | Bayesian Meta-Learning | 探索冷啟動問題；資料需求與效果待核對 |
| Lost in the Middle: How Language Models Use Long Contexts (2024) | 長上下文評估 | 精簡 Agent 輸入；非氣象專用研究 |

## 6. Step 5 — Article Summary Table

| Reference / DOI | AI Success Path | Research Problem | Proposed Technique | Dataset / Scenario | Evaluation Metrics / Baseline | Key Findings | Limitations | Relevance to Our Project | Adoption Decision |
|---|---|---|---|---|---|---|---|---|---|
| TBD | Agentic AI | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Pending |
| TBD | Personalized AI | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Pending |
| TBD | Knowledge-Augmented AI | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Pending |
| TBD | Trustworthy AI | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Pending |

補充記錄每個重要實驗結果的頁碼、表格或圖號；若引用改善百分比，須確認分母、比較基準與指標，不將室內熱舒適研究直接解讀為戶外成效

## 7. Step 6 — Technique Selection

依照文獻證據、需求匹配、資料可得性、實作成本、可靠性與評估可行性進行判斷

| 決策 | 意義 |
|---|---|
| Adopt | 有明確需求，證據與實作條件支持 |
| Partially Adopt | 僅轉用部分方法，需調整情境或假設 |
| Defer | 有潛力，但目前資料或資源不足 |
| Exclude | 不符合專題需求或成本大於預期價值 |

可將選定技術與簡單 baseline 比較，例如：直接 LLM 生成 vs. 規則引擎＋LLM 解釋；固定偏好 vs. 個人檔案。建議衡量數值一致率、來源可追溯率、行動建議適切性、延遲及使用者回饋。這些是擬議指標，並非已完成實驗結果

## 8. Step 7 — Paper Refactor

### 8.1 Introduction

補充 LLM Agent、個人化建模、外部知識整合與可靠生成的研究背景。說明為何專題需要將環境資料轉化為具個人差異、證據與限制的行動建議。研究缺口必須由文獻支持，不宜直接聲稱沒有任何既有系統

### 8.2 Related Work

建議章節如下（可依 IEEE 篇幅調整）：

- A. LLM-Based Autonomous Agents
- B. Personalized AI and Preference Learning
- C. Knowledge-Augmented Generation
- D. Reliable and Explainable AI Recommendations

每節遵循 Existing Research → Techniques → Limitations → Relevance to Our Project。將 Article Summary Table 的比較結果轉化為綜合分析，而非逐篇摘要堆疊

### 8.3 Proposed Scheme

![候選系統架構](images/02_system_architecture.png)

圖中區分官方即時資料、個人偏好與領域知識；LLM 負責理解與解釋，規則引擎負責關鍵決策，並保留資料品質檢查及回饋更新機制。虛線表示候選或需確認的流程。RAG 與進階學習尚未定案；目前架構為設計建議而非已實作或已驗證結果

## 9. Step 8 — Infographic & Submission

![AI 技術與研究整合圖](images/03_research_integration.png)

建議繳交的主資訊圖表呈現 AI Success Paths → Article Summary Table → 待驗證研究問題 → Proposed Scheme → 論文更新。另附系統架構圖以說明方法如何落地

## 10. AI 對話執行腳本

依序開啟多輪對話，保留原始問題、AI 回應、來源核對、自己的修正與採用理由

### Prompt 1 — Success Paths

> Based on my final project, Personalized Weather Assistant Agent, identify the most relevant AI success paths. Explain their important techniques, relevance to my project, and why other success paths are less suitable.

### Prompt 2 — Potential Techniques

> Analyze the current system architecture and research gaps of my project. Identify potential AI techniques that can address each problem. Compare their feasibility, implementation costs, limitations, and expected benefits.

### Prompt 3 — Literature Search

> Find 8–12 relevant peer-reviewed academic papers supporting the selected AI techniques. Include foundational and recent studies. Verify their DOI, publication venue, methodology, experimental results, and limitations. Clearly mark unverified details. Do not fabricate references.

### Prompt 4 — Article Summary Table

> Create a detailed article summary table covering AI success path, research problem, proposed technique, dataset, evaluation metrics, baselines, key findings, limitations, relevance to my project, and adoption decision. Include source locations for important numerical findings.

### Prompt 5 — Technique Selection

> Based on the verified article summary table, evaluate which techniques should be adopted, partially adopted, deferred, or excluded from my project. Explain the evidence and trade-offs behind each decision.

### Prompt 6 — Paper Refactor

> Using the verified article summary table and technique selection results, refactor the relevant parts of the Introduction, Related Work, and Proposed Scheme of my IEEE conference paper. Distinguish existing research findings from proposed contributions. Do not invent experimental results.

### Prompt 7 — Infographic

> Design an academic infographic illustrating the relationships between AI success paths, potential techniques, supporting literature, research gaps, and our proposed system architecture. Clearly distinguish validated findings from candidate techniques.

## 11. 最終繳交檢查清單

- [v] 完整 AI 對話紀錄（包含查證與修正）
- [v] AI Success Path Analysis（主路徑與輔助路徑）
- [v] Potential Techniques Analysis（問題、技術、取捨）
- [v] Article Summary Table（建議 8–12 篇經核對文獻）
- [v] Introduction 相關段落更新
- [v] Related Work 相關段落更新
- [v] Proposed Scheme 相關段落更新
- [v] 資訊圖表及系統架構圖（依最終技術決策修正）
- [v] 引用與參考文獻一致，無未驗證數值或虛構成果

## 12. 與前期作業的銜接

| 作業 | 目的 |
|---|---|
| DIC3 | 研究問題、研究缺口、系統設計 |
| DIC4 | IEEE conference 論文初稿 |
| 本次作業 | AI 技術選擇與文獻證據 |
| Final Project | 系統實作與效果驗證 |