# Advance RAG with MongoDB

An Advanced Retrieval-Augmented Generation (RAG) project built using MongoDB Atlas Vector Search, HuggingFace Embeddings, and Groq LLMs for semantic retrieval and context-aware AI response generation.

---

# Project Overview

This project implements a complete RAG (Retrieval-Augmented Generation) pipeline where documents are processed, converted into embeddings, stored in MongoDB Atlas Vector Database, and retrieved using semantic similarity search to generate accurate AI-powered responses.

The project demonstrates:
- Vector Embedding Generation
- Semantic Search
- MongoDB Atlas Vector Search
- Retrieval-Augmented Generation (RAG)
- Context-Aware AI Responses
- LLM Integration using Groq

---

# Workflow

```text
Documents
   ↓
Text Chunking
   ↓
HuggingFace Embeddings
   ↓
MongoDB Atlas Vector Storage
   ↓
Vector Similarity Search
   ↓
Context Retrieval
   ↓
Groq LLM
   ↓
Final AI Response
```

---

# Features

- Document ingestion and preprocessing
- Recursive text chunking
- Embedding generation using HuggingFace models
- MongoDB Atlas Vector Search integration
- Semantic similarity retrieval
- Context-aware AI response generation
- Groq LLM integration
- End-to-end Advanced RAG pipeline

---

# Technologies Used

- Python
- MongoDB Atlas
- PyMongo
- LangChain
- HuggingFace Embeddings
- Groq
- Llama 3.3 70B
- Vector Search
- Jupyter Notebook

---

# Embedding Model

```python
sentence-transformers/all-MiniLM-L6-v2
```

Embedding Dimension:
```text
384
```

---

# LLM Used

```text
llama-3.3-70b-versatile
```

via Groq API.

---

# MongoDB Atlas Vector Search

This project uses MongoDB Atlas Vector Search for:
- Storing embeddings
- Semantic retrieval
- Vector similarity search
- Context retrieval for RAG pipelines

---

# Installation

## Clone Repository

```bash
git clone https://github.com/Shubhamsaurav205/Advance-RAG-with-MongoDB.git
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Environment Variables

Create `.env` file:

```env
GROQ_API_KEY=your_api_key
```

---

# Run Project

```bash
jupyter notebook
```

---

# Future Improvements

- Streamlit UI integration
- Hybrid Search
- Multi-document retrieval
- Conversational Memory
- Agentic RAG workflow
- Multi-modal RAG

---

# Learning Outcomes

Through this project, I explored:
- Advanced RAG Architectures
- Vector Databases
- Semantic Search
- MongoDB Atlas Vector Search
- Embedding Pipelines
- LLM Integration
- Retrieval-Augmented Generation
- Context-Aware AI Systems

---

# Author

Shubham Saurav Pathak

Artificial Intelligence Enthusiast | GenAI | RAG | LangChain | Vector Databases