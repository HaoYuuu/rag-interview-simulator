# 智慧面試模擬系統（RAG ＋ CoT）

以 RAG 檢索增強與兩階段思維鏈（CoT）打造的 AI 面試官。以「Python 後端工程師」職缺為情境，依題庫查核求職者的回答、即時評分，並根據回答內容深入追問。

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Colab](https://img.shields.io/badge/Run%20on-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1.x-1C3C3C)
![FAISS](https://img.shields.io/badge/Vector%20DB-FAISS-0467DF)
![Gradio](https://img.shields.io/badge/UI-Gradio-F97316)

| 程式 | 說明 | Colab |
|---|---|---|
| [`interview_simulator.ipynb`](code/interview_simulator.ipynb) | 線上面試：RAG 檢索 → Planner → Writer → Gradio 介面 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1BuxRK_79OLxonQ59NfMHRekDh2omDzLl?usp=sharing) |
| [`build_vector_db.ipynb`](code/build_vector_db.ipynb) | 離線建庫：讀取題庫 → 切塊 → 向量化 → 輸出 `faiss_db.zip` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/19LGfamEnZSjQ3IOqKjKFYyPmsRisE-34?usp=sharing) |

---

## 功能

- **RAG 檢索**：以「面試問題＋求職者回答」作為查詢，從 FAISS 取回最相關的 4 段題庫內容
- **Planner（CoT 第一階段）**：輸出事實查核、深度評估、0–100 分評分與下一步策略
- **Writer（CoT 第二階段）**：將分析轉為 200 字內的口語回覆，先回饋再追問
- **雙欄介面**：左側為面試對話，右側為每輪分析報告（最新一輪置頂）
- **可替換題庫**：換掉資料集並重建向量資料庫，即可改成其他職缺的面試官

## 系統架構

```mermaid
flowchart LR
    subgraph Offline["離線建庫（build_vector_db.ipynb）"]
        A[題庫 txt / pdf / docx] --> B[切塊<br/>500 / overlap 100] --> C[EmbeddingGemma] --> D[(faiss_db.zip)]
    end
    subgraph Online["線上面試（interview_simulator.ipynb）"]
        E[求職者回答] --> F[RAG 檢索 Top-4] --> G[Planner] --> H[Writer] --> I[Gradio 介面]
    end
    D -- gdown 下載載入 --> F
    I -- 追問成為下一題 --> E
```

## 專案結構

```
rag-interview-simulator/
├── code/
│   ├── interview_simulator.ipynb   # 主程式：線上面試與 Gradio 介面
│   └── build_vector_db.ipynb       # 離線建庫：產生 faiss_db.zip
├── data/
│   ├── db_BQ.txt                   # 行為問題 35 題
│   ├── db_Tech.txt                 # 技術問題 40 題
│   ├── db_JD.txt                   # 職位描述 26 筆
│   └── faiss_db.zip                # 已建好的向量資料庫
└── README.md
```

## 快速開始

本專案設計在 Google Colab 上執行，不需在本機安裝環境。若要取得完整檔案：

```bash
git clone https://github.com/HaoYuuu/rag-interview-simulator.git
```

### 1. 準備 API 金鑰

| 金鑰 | 用途 | 取得位置 |
|---|---|---|
| HuggingFace Token | 下載 `google/embeddinggemma-300m`（需先在模型頁面同意使用條款） | [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens) |
| Groq API Key | 呼叫 `openai/gpt-oss-120b` | [console.groq.com/keys](https://console.groq.com/keys) |

在 Colab 左側「🔑 密鑰」新增以下兩項，並開啟「筆記本存取權」：

| 名稱 | 值 |
|---|---|
| `HuggingFace` | HuggingFace Token |
| `Groq` | Groq API Key |

### 2. 執行主程式

1. 以上方 Colab 連結開啟 `interview_simulator.ipynb`
2. 選單「執行階段」→「全部執行」
3. 程式會自動從 Google Drive 下載 `faiss_db.zip` 並載入
4. 點擊輸出中的 Gradio 公開連結（`*.gradio.live`），即可開始面試

> 安裝套件後若出現匯入錯誤或套件版本衝突，請「重新啟動工作階段」後再全部執行一次。

### 3. 使用方式

1. 依面試官開場白進行自我介紹，按「送出回答」
2. 左側會出現面試官的回饋與追問，右側最上方會出現本輪的分析報告與分數
3. 按「🔄 重新面試」可清空對話，重新開始

## 自訂題庫

1. 開啟 `build_vector_db.ipynb`，執行第一格，建立 `uploaded_docs/` 資料夾
2. 將題庫檔案（`.txt`、`.pdf`、`.docx`）上傳到 `uploaded_docs/`
3. 全部執行，下載產生的 `faiss_db.zip`
4. 上傳到 Google Drive，設為「知道連結的任何人可檢視」
5. 將 `interview_simulator.ipynb` 中 gdown 那一格的檔案 ID（`!gdown -O faiss_db.zip <檔案 ID>`）換成新檔案的 ID，也就是分享連結中 `/d/` 與 `/view` 之間的字串

> 不想使用雲端時，可以把本儲存庫的 `data/faiss_db.zip` 直接上傳到 Colab 工作目錄，並略過 gdown 下載那一格。
> 想直接使用本儲存庫的題庫重建，將 `data/` 中的三個 `.txt` 上傳到 `uploaded_docs/` 即可。

## 資料集

資料集由 AI 生成後經人工整理，格式為 JSON（存成 `.txt` 以便 `TextLoader` 讀取）。

| 檔案 | 內容 | 主要欄位 |
|---|---|---|
| `db_BQ.txt` | 行為問題 35 題 | `question`、`intent`、`star_criteria`、`red_flags` |
| `db_Tech.txt` | 技術問題 40 題（Junior–Senior） | `question`、`reference_answer`、`key_concepts`、`missing_points_trigger` |
| `db_JD.txt` | Python 後端職缺 26 筆 | `responsibilities`、`requirements`、`culture_fit` |

資料集位於本儲存庫的 [`data/`](data/)，亦可從 [Google Drive](https://drive.google.com/drive/folders/1YJBkWG1QnW1_eZe1mOsBWqrFm8bpf0av?usp=sharing) 下載。

## 技術棧

| 類別 | 使用技術 |
|---|---|
| 語言模型 | `openai/gpt-oss-120b`（Groq，透過 `aisuite` 呼叫） |
| 嵌入模型 | `google/embeddinggemma-300m` |
| 框架 | LangChain、langchain-community、langchain-huggingface |
| 向量資料庫 | FAISS（faiss-cpu） |
| 介面 | Gradio |
| 文件載入 | TextLoader、PyPDFLoader、Docx2txtLoader |
| 執行環境 | Google Colab（套件以安裝當下的最新版為準） |

## 已知限制

- 輸入框空白時送出，仍會呼叫模型並產生分析
- 自我介紹等開放題中，條件不符（如年資）可能被歸為「事實錯誤」
- Writer 偶爾會自行假設求職者的稱呼
- Gradio 公開連結有效期限為一週，每次重新執行會產生新連結

## 未來規劃

- [ ] 面試結束後的整場總評報告
- [ ] 空白輸入防呆
- [ ] 履歷上傳，依個人經歷出題
- [ ] 讓使用者選定目標職缺
- [ ] 將 `theme` 移至 `launch()`，完整支援 Gradio 6.0

## 作者

**陳昊宇**（[@HaoYuuu](https://github.com/HaoYuuu)）｜國立中央大學 資訊工程學系｜115-1 Python 程式設計 期末專題
