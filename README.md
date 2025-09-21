

# LangChain Learning 

This repository is my **learning playground with LangChain**. It covers the end-to-end flow of working with different files, converting them into documents, creating embeddings, storing them in vector databases, and finally running queries through prompts + LLMs.

---

## 📖 What’s Included

* **Data ingestion**: Load text, PDF, XML, and arXiv files into `Document` objects
* **Chunking**: Use text splitters (`CharacterTextSplitter`, `RecursiveCharacterTextSplitter`, `HTMLTextSplitter`, etc.)
* **Embeddings**:

  * OpenAI (`openai.ipynb`)
  * HuggingFace (`huggingface.ipynb`)
  * Ollama (`ollamaembedding.ipynb`)
* **Vector stores**:

  * **Chroma** (`Chroma.ipynb`) with `chroma.sqlite3`
  * **FAISS** (`Faiss.ipynb`, `index.faiss`, `index.pkl`)
* **Querying**: Search chunks by similarity or MMR and feed results into an LLM
* **Prompts & LLMs**: Practice with LangChain `PromptTemplate`, `ChatPromptTemplate`, and LLM calls
* **Simple app**: `app.py` + `Simpleapp.ipynb` for a minimal demo interface

---

## 🗂 Project Files

Some key files in this repo:

* `DataIngestion.ipynb` → Load text/PDF/arXiv into docs
* `CharacterTextSplitter.ipynb` → Basic chunking
* `RecursiveCharacterTextSplitter.ipynb`, `RecursiveJsonSplitter.ipynb` → Advanced splitting
* `embedding.ipynb` → Embedding workflow overview
* `Chroma.ipynb` / `Faiss.ipynb` → Vector DB storage
* `huggingface.ipynb`, `openai.ipynb`, `ollamaembedding.ipynb` → Embedding backends
* `app.py` / `Simpleapp.ipynb` → Small app demo

Supporting files: `attention.pdf`, `speech.txt`, `records.xml` used for testing.

---

## 🚀 Setup

```bash
git clone <repo-url>
cd langchain

# create virtual env
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# install deps
pip install -r requirements.txt

# add API keys (if using OpenAI/HuggingFace) in .env
```

---

## ⚡ Workflow

1. **Ingest** → Load files into `Document`
2. **Chunk** → Split docs into smaller pieces
3. **Embed** → Generate embeddings with OpenAI / HF / Ollama
4. **Store** → Save embeddings in Chroma or FAISS
5. **Query** → Retrieve chunks and pass them to LLMs
6. **Answer** → Get responses with LangChain prompts

---

## 🎯 Purpose
It’s a repo how I explore LangChain basics and practice with different embeddings and vector databases. Much of this learning is inspired by tutorials from Krish Naik’s YouTube channel, which explains LangChain and RAG concepts in a beginner-friendly way.


