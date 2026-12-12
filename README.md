# 個人化天氣助理：AI 技術選擇與研究規劃

本專案是國立中興大學 AIoT 課程的研究與作業文件，探討如何結合多來源環境資料、使用者行程與個人偏好，提供具情境與依據的戶外準備建議。本資料夾包含作業計畫、IEEE 格式論文原始碼、PDF 文件與圖表

**目前階段：研究提案與文件整理。** 天氣助理系統尚未實作，也尚未完成模擬、使用者研究或成效驗證。文件中的架構、規則、評估指標與預期效益屬於規劃內容

## 研究方向

論文分析十種 Deep Learning Success Paths，並選出三個與專題最相關的方向：

- **AI Agents**：協調工具與資料取得流程
- **Context-Aware Recommendation**：依行程、活動情境及已確認偏好調整建議
- **NLP 與 LLM**：解析自然語言需求，並根據決策紀錄產生說明

擬議系統以臺灣使用者指定的行程停留點為範圍，規劃整合中央氣象署及環境部資料，評估降雨、紫外線、空氣品質與溫熱舒適等面向。其目標是協助解讀及運用環境資訊，而非自行預報天氣或進行醫療診斷

## 擬議流程

1. 解析使用者需求，確認地點、時間、活動與戶外暴露等行程資訊
2. 取得環境資料及使用者核准的偏好，依各停留點進行時空對齊與資料品質檢查
3. 以具版本紀錄的規則產生建議與必要防護提醒，並保留資料來源及限制
4. 由 LLM 根據決策紀錄產生說明，經驗證後呈現；驗證失敗時使用結構化或範本回覆
5. 彙整各停留點的建議；偏好更新須經使用者明確確認

個人偏好不能移除必要防護提醒。若資料不適用或缺失，系統應揭露限制，並避免對該面向作出無依據的判斷。上述皆為設計目標，尚待實作與驗證

## 檔案導覽

| 檔案 | 說明 |
| --- | --- |
| [Plan.md](Plan.md) | 作業流程、候選技術、文獻研究方法、對話腳本與繳交檢查表 |
| [Weather_Assistant_main.tex](Weather_Assistant_main.tex) | IEEE conference 格式論文原始碼，包含文獻回顧、擬議架構與評估計畫 |
| [DL success paths 論文 PDF](<DL success paths_A Personalized Weather Assistant for Context-Aware Decisions Using Multi-Source Environmental Data.pdf>) | 以 DL success paths 命名的 PDF 文件 |
| [個人化天氣助理 PDF](<A Personalized Weather Assistant for Context-Aware Decisions Using Multi-Source Environmental Data - 複製.pdf>) | 以個人化天氣助理論文命名的 PDF 文件 |
| [Complete_Session.pdf](Complete_Session.pdf) | 專案附帶的完整 session PDF |
| [Infographic.png](Infographic.png) | 專案附帶的資訊圖表 |
| [images/01_workflow.png](images/01_workflow.png) | 作業執行流程圖 |
| [images/02_system_architecture.png](images/02_system_architecture.png) | 候選系統架構圖 |
| [images/03_research_integration.png](images/03_research_integration.png) | AI 技術與研究整合圖 |

建議先閱讀 `Plan.md` 了解作業脈絡，再閱讀論文原始碼中的技術選擇、Proposed Scheme 與 Evaluation Plan。計畫文件中的候選技術及文獻清單屬於工作規劃，應搭配論文內容與原始來源查核

## 編譯論文

可使用 Overleaf，或安裝包含 `IEEEtran` 文件類別及原始碼所需套件的 LaTeX 發行版，在專案根目錄執行：

```bash
pdflatex -interaction=nonstopmode Weather_Assistant_main.tex
pdflatex -interaction=nonstopmode Weather_Assistant_main.tex
```

執行兩次可更新交叉引用。參考文獻寫在 `.tex` 檔案中，不需另行執行 BibTeX。本環境未提供 LaTeX 編譯器，以上編譯步驟尚未實際驗證；既有 PDF 與目前原始碼是否完全一致也尚未確認

