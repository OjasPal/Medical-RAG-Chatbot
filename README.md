<div align="center">

# 🩺 Medical RAG Chatbot

An end-to-end, context-aware Medical Assistant powered by Retrieval-Augmented Generation (RAG). Built using **LangChain**, **Groq (OpenAI GPT-OSS 20B)**, **Pinecone Vector DB**, and **BAAI/bge-small-en-v1.5** embeddings, containerized with **Docker**, and deployed on **Google Cloud Run** (`asia-south2`).

<p align="center">
  <a href="https://medical-chatbot-1032077414344.asia-south2.run.app">
    <img src="https://img.shields.io/badge/Launch_Live_App-10B981?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Launch Live Application" />
  </a>
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logo=pinecone&logoColor=white" alt="Pinecone" />
  <img src="https://img.shields.io/badge/Google_Cloud_Run-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white" alt="Google Cloud Run" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="MIT License" />
  </a>
</p>

<p align="center">
  <img src="docs/screenshots/chat-medical-answer.png" alt="Medical RAG Chatbot answering a health question on the live application" width="880" />
</p>

> **Disclaimer:** Educational use only, not medical advice.

</div>

---

## 🏗️ Project Architecture

### 1. Offline Indexing Pipeline (`store_index.py` & `src/helper.py`)

```mermaid
flowchart LR
    PDF["Source PDF: Gale Encyclopedia of Medicine Vol. 1 (data/Medical_book.pdf)"] --> Loader["DirectoryLoader + PyPDFLoader (637 pages)"]
    Loader --> Splitter["RecursiveCharacterTextSplitter (chunk_size=500, overlap=20 -> 5,860 chunks)"]
    Splitter --> Embed["HuggingFaceEmbeddings (BAAI/bge-small-en-v1.5, 384-dim)"]
    Embed --> Pinecone[("Pinecone Serverless Index (medicalbot, cosine, aws/us-east-1)")]
```

### 2. Live Query & Conversational RAG Pipeline (`app.py` & `src/prompt.py`)

```mermaid
flowchart TD
    User["User Medical Question"] --> Route["Flask POST /get Endpoint"]
    Route --> Lazy["Lazy-Loaded RAG Chain (get_conversational_rag_chain)"]
    Lazy --> QueryEmbed["HuggingFaceEmbeddings (BAAI/bge-small-en-v1.5)"]
    QueryEmbed --> Retriever["Pinecone VectorStore Retriever (top-k, k=2)"]
    Retriever --> Format["format_docs Context Formatter"]
    Memory[("Session Memory: RunnableWithMessageHistory + ChatMessageHistory (POST /clear resets)")] <--> Prompt["ChatPromptTemplate (System Rules + History + User Input)"]
    Format --> Prompt
    Route --> Prompt
    Prompt --> LLM["ChatGroq LLM (openai/gpt-oss-20b)"]
    LLM --> Parser["StrOutputParser"]
    Parser --> Response["Grounded Medical Response"]
```

1. **User Query**: Input received via the Flask `/get` endpoint.
2. **Context Retrieval**: Query embedded on-the-fly using `BAAI/bge-small-en-v1.5` and matched against index vectors in Pinecone (k=2).
3. **Prompt Augmentation**: Top relevant passages injected into a strict system prompt preventing non-medical responses and masking system internal phrases.
4. **LLM Generation**: High-throughput inference executed via Groq's LPUs running `openai/gpt-oss-20b`.
5. **Session Memory**: In-memory `RunnableWithMessageHistory` tracks multi-turn conversational context per session.

---

## 📚 Dataset & Ingestion

This RAG chatbot is indexed using **Volume 1 (A–B)** of ***The Gale Encyclopedia of Medicine (2nd Edition)***, edited by Jacqueline L. Longe (Gale Group), loaded from `data/Medical_book.pdf`.

- **Source Material:** Volume 1 (`A–B`) of the five-volume medical reference covering diseases, symptoms, diagnostic tests, and treatments.
- **Storage & Indexing:** Extracted text chunks are embedded using `BAAI/bge-small-en-v1.5` and stored in a Serverless vector index (`medicalbot`) on **Pinecone**.
- **Notice:** The raw source PDF is excluded from this repository to respect publisher copyright.

### Ingestion Stats

| Metric | Verified Value | Source in Repo |
| :--- | :--- | :--- |
| **Source Document** | *The Gale Encyclopedia of Medicine* (2nd Ed.), **Volume 1: A–B** (`data/Medical_book.pdf`) | `store_index.py`, `src/helper.py` |
| **Page Count** | `637` pages | `trials.ipynb` (`len(extracted_data) == 637`) |
| **Chunk Count** | `5,860` text chunks | `trials.ipynb` (`len(text_chunks) == 5860`) |
| **Chunk Size / Overlap** | `500` characters / `20` characters (`RecursiveCharacterTextSplitter`) | `src/helper.py` (`text_split`) |
| **Embedding Model & Dimension** | `BAAI/bge-small-en-v1.5` — `384` dimensions (`cosine` similarity) | `src/helper.py`, `store_index.py`, `trials.ipynb` |
| **Top-k at Query Time** | `k = 2` | `app.py` (`search_kwargs={"k": 2}`) |

---

## 🚀 Key Features & Backend Innovations

- **Lazy-Initialization Pattern:** Heavy machine learning models (`HuggingFaceEmbeddings`) and Pinecone connections are initialized lazily inside route execution rather than module load time. This enables sub-second Gunicorn startup, satisfying Cloud Run health checks and preventing 503 deployment failures.
- **Stateful Memory Management:** Includes a `/clear` endpoint to purge active chat histories dynamically.
- **Custom Responsive UI:** Dark-themed dashboard designed with CSS flexbox layout, async JavaScript fetch calls, auto-scrolling message streams, and real-time backend status indicators.
- **Production Containerization:** Optimized `Dockerfile` running Python 3.10-slim with single-worker, multi-threaded Gunicorn execution (`--threads 8`).

---

## 🛠️ Tech Stack

| Component | Technology Used |
|---|---|
| **Framework** | Flask, Gunicorn |
| **Orchestration** | LangChain (LCEL) |
| **LLM Provider** | Groq (`openai/gpt-oss-20b`) |
| **Embeddings** | HuggingFace (`BAAI/bge-small-en-v1.5`) |
| **Vector Database** | Pinecone |
| **Deployment** | Google Cloud Run (`asia-south2`) |
| **Secret Management** | Google Secret Manager |
| **Frontend** | HTML5, CSS3, JavaScript (Fetch API) |

---

## 📁 Repository Structure

```text
Medical-RAG-Chatbot/
│
├── docs/
│   └── screenshots/
│       └── chat-medical-answer.png # Live application screenshot
├── src/
│   ├── __init__.py
│   ├── helper.py          # Data loaders, text splitters, & embedding downloads
│   └── prompt.py          # LangChain ChatPromptTemplate definitions
├── static/
│   └── style.css          # UI styling
├── templates/
│   └── chat.html          # Web interface
│
├── env.example             # Local environment template
├── .gitignore              # Excluded data, environments, and secrets
├── app.py                  # Core Flask server & lazy-loading RAG logic
├── Dockerfile              # Container spec for Cloud Run
├── LICENSE                 # Repository license
├── README.md               # Project documentation
├── requirements.txt        # Production Python dependencies
├── store_index.py          # One-time script to chunk PDF and build Pinecone index
└── trials.ipynb            # Notebook containing pipeline development trials
```

---

## 🔐 Security & Local Setup

We use **Google Secret Manager** in production to securely inject API keys into the container. However, an `env.example` file is included so developers can easily see which environment variables are required to run the project locally.

**1. Clone the repository:**

```bash
git clone https://github.com/OjasPal/Medical-RAG-Chatbot.git
cd Medical-RAG-Chatbot
```

**2. Create a virtual environment & install dependencies:**

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

**3. Configure environment variables:**

Rename `env.example` to `.env` and insert your API credentials.

**4. Run locally:**

```bash
python app.py
```

---

## ☁️ Production Deployment

This application is containerized via `Dockerfile` and deployed to Google Cloud Run using Secret Manager for credential handling:

```bash
gcloud run deploy medical-chatbot \
  --source . \
  --region asia-south2 \
  --memory 2Gi \
  --cpu 2 \
  --allow-unauthenticated \
  --set-secrets GROQ_API_KEY=GROQ_API_KEY:latest,PINECONE_API_KEY=PINECONE_API_KEY:latest
```

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](https://github.com/OjasPal/Medical-RAG-Chatbot/blob/main/LICENSE) file for details.
