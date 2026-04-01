# 🧠 Hybrid RAG System (BM25 + Semantic Search + Reranking)

A production-style Retrieval-Augmented Generation (RAG) system that combines **keyword search (BM25)** and **semantic search (embeddings)**, followed by **reranking** and **structured LLM outputs**.

---

## 🚀 Why this project?

Most RAG systems rely only on semantic search, which often fails on:

* Exact keyword queries (e.g., error codes, identifiers)
* Rare terms or domain-specific language

This project solves that by combining:

* Keyword-based retrieval using **BM25**
* Semantic retrieval using **FAISS**
* Result fusion + reranking for higher relevance

---

## 🏗️ System Architecture

```
User Query
    │
    ├──► BM25 Retriever (keyword search)
    │
    ├──► FAISS Retriever (semantic search)
    │
    ├──► Hybrid Fusion (score normalization + merge)
    │
    ├──► Reranker (LLM / cross-encoder)
    │
    └──► LLM Generator (structured output)
```

---

## ⚙️ Tech Stack

* Python
* FAISS — semantic vector search
* rank_bm25 — keyword-based retrieval
* OpenAI / embedding models — vector generation
* (Optional) LangChain — orchestration

---

## 📦 Features

* ✅ Document chunking and metadata storage
* ✅ Semantic search with vector similarity
* ✅ Keyword search using BM25
* ✅ Hybrid retrieval (BM25 + embeddings)
* ✅ Score normalization and weighted ranking
* ✅ Reranking for improved relevance
* ✅ Structured LLM outputs (JSON format)

---

## 🧠 How it works

### 1. Indexing

* Documents are split into chunks
* Each chunk is:

  * Embedded into vectors (for FAISS)
  * Tokenized (for BM25)
* Stored as:

  * `documents[]`
  * `metadata[]`

---

### 2. Retrieval

#### Semantic Search

* Query → embedding → vector similarity search in FAISS
* Returns top-k relevant chunks

#### Keyword Search

* Query → tokenized → BM25 scoring
* Returns top-k keyword matches

---

### 3. Hybrid Fusion

* Normalize BM25 and FAISS scores
* Combine using weighted ranking:

```python
final_score = alpha * bm25_score + beta * faiss_score
```

---

### 4. Reranking

* Top results are reranked using:

  * LLM-based ranking OR
  * Cross-encoder models

Improves precision significantly.

---

### 5. Response Generation

* Top-ranked chunks are passed to the LLM
* Output is structured as JSON:

```json
{
  "answer": "...",
  "sources": ["doc1", "doc2"],
  "confidence": "high"
}
```

---

## 📂 Project Structure

```
project/
│
├── retrievers/
│   ├── faiss_retriever.py
│   ├── bm25_retriever.py
│
├── hybrid/
│   ├── hybrid_search.py
│
├── reranker/
│   ├── rerank.py
│
├── llm/
│   ├── generate.py
│
├── data/
│   ├── documents.json
│
├── main.py
└── README.md
```

---

## ▶️ Getting Started

### 1. Install dependencies

```bash
pip install faiss-cpu rank-bm25 numpy
```

---

### 2. Run the system

```bash
python main.py
```

---

### 3. Example query

```python
search("How to fix database connection error?")
```

---

## 📊 Example Output

```
Answer: Check your database credentials and ensure the connection string is correct.

Sources:
- backend_docs.md
- db_troubleshooting.md

Confidence: High
```

---

## 🔥 Key Learnings

* Hybrid search outperforms standalone semantic search
* BM25 is essential for exact-match retrieval
* Reranking significantly improves final results
* Retrieval quality directly impacts LLM output

---

## 🚧 Future Improvements

* Add streaming responses
* Integrate UI (Streamlit / React)
* Replace in-memory storage with vector DB (e.g., Pinecone)
* Advanced reranking with transformer models
* Query expansion and rewriting

---

## 💡 Use Cases

* Developer documentation assistant
* Internal knowledge base search
* Customer support automation
* AI copilots

---

## 🧨 Resume Highlight

> Built a hybrid retrieval system using BM25 and dense embeddings with reranking, improving relevance in LLM-powered question answering.

---

## 🤝 Contributions

Feel free to fork, improve, and experiment 🚀
