

# 📘 **Google Cloud Vertex AI RAG System (ADK Powered)**

*Full-stack Retrieval-Augmented Generation system with auto-generated backend + dev UI.*

---

## 🚀 **Badges**

### **Tech Stack**

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-Auto--Generated-009688?logo=fastapi)
![React](https://img.shields.io/badge/React-18-blue?logo=react)
![Vite](https://img.shields.io/badge/Vite-Bundler-646CFF?logo=vite)
![Google Cloud](https://img.shields.io/badge/GCP-Cloud%20Platform-4285F4?logo=googlecloud)
![Vertex AI](https://img.shields.io/badge/Vertex%20AI-RAG%20Core-FF8A65?logo=googlecloud)
![Gemini](https://img.shields.io/badge/Gemini-2.5%20Flash-4285F4?logo=google)

---

### **Project Status**

![Status](https://img.shields.io/badge/Status-Development-yellow)
![License](https://img.shields.io/badge/License-MIT-green)
![Contributions](https://img.shields.io/badge/Contributions-Welcome-blue)

---

## 🧠 **Overview**

This project implements a **full Retrieval-Augmented Generation (RAG) system** powered by:

* **Google Cloud Vertex AI**
* **Google ADK (Agents Developer Kit)**
* **Gemini 2.5 Flash**
* **Auto-generated FastAPI backend**
* **Auto-generated Dev UI for agent/tool execution**

It includes complete tools for:

* Corpus creation
* Document ingestion
* Corpus info / metadata
* RAG querying
* Listing corpora
* Removing documents
* Removing entire corpora

---

## ⭐ **Why I Chose Google Cloud RAG Instead of OpenAI (AI Engineer Perspective)**

As an **AI Engineer**, I prioritize fast development, scalability, and minimal infrastructure maintenance.
Here are the reasons I chose **Vertex AI RAG + ADK** over traditional OpenAI-based RAG:

### ✅ **1. Native RAG Platform (OpenAI doesn’t have this)**

Vertex AI provides **built-in**:

* Document corpora
* Document ingestion with PDF/Drive/GCS support
* Automatic chunking & indexing
* Native query API
* Metadata filtering

OpenAI requires:

* Your own vector DB (FAISS, Pinecone, Chroma)
* Your own chunking logic
* Your own document pipeline

Huge time saver.

---

### ✅ **2. Google ADK = Auto Backend + Auto UI**

ADK gives me:

* Auto FastAPI backend
* Auto Routing
* Auto Tools execution
* Auto state management
* Auto Streaming
* Auto Dev UI

With OpenAI agents/assistants, I would have to build:

* Backend APIs
* Tool routers
* UI manually
* Logs
* Agent state
* Error handling

ADK saved **70–80% development time**.

---

### ✅ **3. Enterprise-Ready (IAM, Logging, VPC-SC)**

Google Cloud includes:

* IAM per API
* Organization policies
* Secure service accounts
* Audit logs
* VPC-SC

OpenAI only provides API keys → not suitable for enterprise.

---

### ✅ **4. Gemini Models Handle Larger Documents**

Gemini 2.5 Flash supports:

* Long PDFs
* Google Docs
* Tables
* Images
* High-token contexts

Better for real RAG pipelines.

---

### ✅ **5. Lower Cost**

Gemini Flash = extremely cheap for:

* Embeddings
* RAG processing
* Text generation

OpenAI GPT-4o becomes expensive quickly.

---

# 🏗️ **Architecture**

```
┌──────────────────────┐
│ Google ADK Dev UI    │  ← Web Interface (auto generated)
└─────────┬────────────┘
          │
┌─────────▼────────────┐
│ ADK FastAPI Backend  │  ← Auto-generated agent server
└─────────┬────────────┘
          │ Tools API
┌─────────▼────────────┐
│ RAG Tools (Python)   │  ← add_data, rag_query, corpora mgmt...
└─────────┬────────────┘
          │ Vertex API Calls
┌─────────▼────────────┐
│ Vertex AI RAG Corpus │  ← Stores & indexes documents
└─────────┬────────────┘
          │
┌─────────▼────────────┐
│ Gemini 2.5 Flash     │  ← Answers using retrieved docs
└──────────────────────┘
```

---

# 📁 **Project Structure**

```
gcp-rag/
│── tools/
│    ├── add_data.py
│    ├── create_corpus.py
│    ├── delete_corpus.py
│    ├── delete_document.py
│    ├── list_corpora.py
│    ├── rag_query.py
│    └── get_corpus_info.py
│
│── agent.py
│── config.py
│── .env
│── README.md
```

---

# ⚙️ **Features**

### 🔍 RAG Query

Ask questions → retrieved chunks → Gemini answers.

### 📤 Add Document (PDF / GCS / Drive)

Ingests documents automatically.

### 📚 Corpus Management

Create / list / update / delete.

### 📝 Metadata & Debugging

View full corpus info via a simple tool call.

### 🖥️ Auto UI

Access at:

```
http://127.0.0.1:8000/dev-ui
```

---

# 🏁 **Installation & Run**

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Authenticate with GCP

```bash
gcloud auth application-default login
```

### 3. Start ADK Web Server

```bash
adk web
```

### 4. Open the UI

```
http://127.0.0.1:8000
```

---

# 👨‍💻 **About This Project (AI Engineer Notes)**

I chose this stack because it lets me:

* Build full RAG systems extremely fast
* Avoid maintaining my own vector database
* Use Google Cloud's secure and enterprise-ready ecosystem
* Leverage Gemini models optimized for long documents
* Focus on **tools and logic**, not infrastructure

This project is a foundation for:

* Enterprise knowledge bots
* AI assistants
* Document Q&A systems
* AI-powered enterprise search
* Internal company copilots

---

# 🤝 **Contributions**

Pull requests are welcome!
For major changes, please open an issue first.

---

# 📄 **License**

MIT License.
