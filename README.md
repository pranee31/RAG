# RAG
# 🚀 Low-Latency RAG-Based Knowledge Assistant

## 📌 Overview

This project implements an **end-to-end Retrieval-Augmented Generation (RAG) pipeline** for question answering over custom documents. It combines **semantic retrieval** with **fast LLM inference** to generate accurate and context-aware responses.

The system is designed to reduce hallucinations by grounding responses in retrieved knowledge and is optimized for **low-latency performance**.

---

## 🎯 Features

* 📄 Document ingestion (text files)
* ✂️ Intelligent text chunking
* 🔍 Semantic search using embeddings
* 🧠 Vector database storage (Chroma / FAISS)
* ⚡ Fast LLM inference using Groq API
* 💬 Context-aware question answering
* 📚 Source-grounded responses

---

## 🏗️ Architecture

1. **Data Loading**

   * Load documents using LangChain document loaders

2. **Text Splitting**

   * Split documents into smaller chunks for efficient retrieval

3. **Embedding Generation**

   * Convert text chunks into vector embeddings

4. **Vector Database**

   * Store embeddings in Chroma / FAISS

5. **Retriever**

   * Fetch relevant chunks based on user query

6. **LLM (Groq)**

   * Generate responses using retrieved context



---
