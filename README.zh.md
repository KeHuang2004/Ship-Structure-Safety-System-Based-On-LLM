# 基于大语言模型的船舶结构安全系统

[English](README.md) · **简体中文**

一个面向船舶结构安全的检索增强生成（RAG）知识库与问答系统。工程师上传规范、报告和手册，系统负责切分、向量化并建立索引。之后就可以和大模型对话，模型会根据检索到的段落回答问题。

## 功能

- **知识库：** 创建、浏览和管理多个知识库
- **文档处理：** 上传文件，按递归字符、Token 或语义方式切分，并可查看和编辑每个文本块
- **向量化与索引：** 对文本块做向量嵌入，存入 FAISS 内积索引
- **检索：** 向量检索后再用交叉编码器重排序
- **对话：** 多会话 RAG 聊天，支持 Markdown 和代码高亮，并自动生成会话标题
- **问答对：** 在文档之外整理和上传问答对

## 系统架构

```text
 Vue 3 + Element Plus（Vite，:11560）
              │  /api（代理）
              ▼
 Flask REST API（:11550）
   ├─ SQLite   知识库、文件、文本块、问答对
   ├─ TinyDB   聊天会话
   └─ FAISS    文本块向量
              │
   ┌──────────┼──────────────┬──────────────────────┐
   ▼          ▼              ▼                      ▼
 嵌入模型    重排序模型     对话模型                远程大模型
 Qwen3-      bge-reranker  DeepSeek-R1-Distill-   （DashScope，
 Embedding-  -v2-m3        Qwen-7B                兼容 OpenAI 接口）
 0.6B :11500 :11510        :11520
 └──────── 用 vLLM 在本地部署 ────────┘
```

## 技术栈

| 层 | 技术 |
| --- | --- |
| 前端 | Vue 3、Vue Router、Pinia、Element Plus、Axios、marked、highlight.js、Vite |
| 后端 | Flask、Flask-RESTful、LangChain 文本切分器、FAISS、SQLite、TinyDB |
| 模型 | 用 vLLM 部署 Qwen3-Embedding-0.6B、bge-reranker-v2-m3、DeepSeek-R1-Distill-Qwen-7B |

## 项目结构

```text
.
├─ backend/
│  ├─ app.py              # Flask 入口
│  ├─ config.py           # 路径、端口、模型配置
│  ├─ resources/          # REST 接口
│  ├─ services/           # 业务逻辑
│  ├─ llm/                # 切分 / 嵌入 / 存储 / 检索 / 重排序 / 生成
│  ├─ run_models/         # vLLM 启动脚本
│  └─ utils/              # 数据库、文件、响应封装
└─ frontend/
   └─ src/
      ├─ views/           # 对话、知识库、文件、文本块、问答对页面
      └─ components/
```

完整的 REST 接口列表和数据库表结构见 [`backend/README.md`](backend/README.md)。

## 快速开始

### 1. 配置

在 `backend/config.py` 中，把 `EMBEDDING_SERVE`、`RERANK_SERVE` 和 `CHAT_SERVE` 下的 `model_path` 改成你本地的模型文件夹。

远程大模型通过环境变量配置，API key 不会写进代码：

| 变量 | 是否必填 | 默认值 |
| --- | --- | --- |
| `DASHSCOPE_API_KEY` | 是 | — |
| `LLM_API_URL` | 否 | DashScope 兼容 OpenAI 的对话接口 |
| `LLM_MODEL` | 否 | `qwen3.5-flash` |

```bash
export DASHSCOPE_API_KEY="sk-..."          # macOS / Linux
$env:DASHSCOPE_API_KEY = "sk-..."          # Windows PowerShell
```

### 2. 启动模型服务（需要 GPU 和 vLLM）

```bash
pip install vllm
python backend/run_models/run_embedding.py
python backend/run_models/run_reranking.py
python backend/run_models/run_chat.py
```

### 3. 启动后端

```bash
cd backend
pip install -r requirements.txt faiss-cpu langchain-text-splitters
python app.py            # 监听 :11550（可用 PORT 环境变量修改）
```

### 4. 启动前端

```bash
cd frontend
npm install
npm run dev              # http://localhost:11560
```
