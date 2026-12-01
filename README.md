# Ship Structure Safety System Based on LLM

**English** · [简体中文](README.zh.md)

A retrieval-augmented (RAG) knowledge base and Q&A system for ship structural safety. Engineers upload rules, reports and manuals, and the system splits, embeds and indexes them. Then they can chat with an LLM that answers from the retrieved passages.

## Features

- **Knowledge bases:** create, browse and manage multiple knowledge bases
- **Document pipeline:** upload files, then split them with recursive-character, token or semantic chunking and inspect or edit every chunk
- **Embedding and indexing:** embed chunks and store them in a FAISS inner-product index
- **Retrieval:** vector search followed by cross-encoder reranking
- **Chat:** multi-session RAG chat with Markdown and code highlighting, plus auto-generated session titles
- **Q&A pairs:** curate and upload question–answer pairs alongside documents

## Architecture

```text
 Vue 3 + Element Plus (Vite, :11560)
              │  /api  (proxy)
              ▼
 Flask REST API (:11550)
   ├─ SQLite   knowledge bases, files, chunks, Q&A pairs
   ├─ TinyDB   chat sessions
   └─ FAISS    chunk vectors
              │
   ┌──────────┼──────────────┬──────────────────────┐
   ▼          ▼              ▼                      ▼
 Embedding   Reranker      Chat model             Remote LLM
 Qwen3-      bge-reranker  DeepSeek-R1-Distill-   (DashScope,
 Embedding-  -v2-m3        Qwen-7B                OpenAI-compatible)
 0.6B :11500 :11510        :11520
 └──────── served locally with vLLM ────────┘
```

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | Vue 3, Vue Router, Pinia, Element Plus, Axios, marked, highlight.js, Vite |
| Backend | Flask, Flask-RESTful, LangChain text splitters, FAISS, SQLite, TinyDB |
| Models | vLLM serving Qwen3-Embedding-0.6B, bge-reranker-v2-m3, DeepSeek-R1-Distill-Qwen-7B |

## Project structure

```text
.
├─ backend/
│  ├─ app.py              # Flask entry point
│  ├─ config.py           # paths, ports, model settings
│  ├─ resources/          # REST endpoints
│  ├─ services/           # business logic
│  ├─ llm/                # Split / Embed / Store / Retrieve / Rerank / Generate
│  ├─ run_models/         # vLLM launch scripts
│  └─ utils/              # database, files, responses
└─ frontend/
   └─ src/
      ├─ views/           # chat, knowledge base, files, chunks, Q&A pairs
      └─ components/
```

The full REST API list and the database schema are in [`backend/README.md`](backend/README.md).

## Getting started

### 1. Configure

In `backend/config.py`, set `model_path` under `EMBEDDING_SERVE`, `RERANK_SERVE` and `CHAT_SERVE` to your local model folders.

The remote LLM is configured with environment variables. Keys are never stored in the code:

| Variable | Required | Default |
| --- | --- | --- |
| `DASHSCOPE_API_KEY` | yes | — |
| `LLM_API_URL` | no | DashScope OpenAI-compatible chat endpoint |
| `LLM_MODEL` | no | `qwen3.5-flash` |

```bash
export DASHSCOPE_API_KEY="sk-..."          # macOS / Linux
$env:DASHSCOPE_API_KEY = "sk-..."          # Windows PowerShell
```

### 2. Start the model servers (GPU with vLLM)

```bash
pip install vllm
python backend/run_models/run_embedding.py
python backend/run_models/run_reranking.py
python backend/run_models/run_chat.py
```

### 3. Start the backend

```bash
cd backend
pip install -r requirements.txt faiss-cpu langchain-text-splitters
python app.py            # listens on :11550 (override with PORT)
```

### 4. Start the frontend

```bash
cd frontend
npm install
npm run dev              # http://localhost:11560
```
