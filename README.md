# Vois-RAG-Chat-Bot-2024
Retrieval-Augmented Generation chatbot that answers questions from custom PDF documents using LangChain, ChromaDB, local LLMs, and Gradio.

# VOIS AI Chatbot

A local AI chatbot that answers questions from PDF documents using **Retrieval-Augmented Generation (RAG)**.

## Project Overview

The chatbot processes PDF documents, converts their content into searchable chunks, retrieves the most relevant information, and uses a local LLM to generate answers based on the retrieved context.

The project was developed as part of a **VOIS Data & Analytics internship project**.

## Main Features

* PDF document processing
* Text chunking and preprocessing
* Semantic search using embeddings
* Persistent vector database
* Context-based question answering
* Local LLM inference
* ChatGPT-style web interface

## Technologies

* Python
* LangChain
* ChromaDB
* Ollama
* Qwen 2.5 3B
* Nomic Embed Text
* Gradio

## RAG Workflow

```text
PDF Documents
      ↓
Text Extraction
      ↓
Text Chunking
      ↓
Embeddings
      ↓
ChromaDB
      ↓
User Question
      ↓
Relevant Context Retrieval
      ↓
Qwen 2.5 3B
      ↓
Generated Answer
```

## What I Learned

* Building RAG applications
* Working with embeddings and vector databases
* Local LLM deployment with Ollama
* Document processing and retrieval
* Improving answer relevance through testing and retrieval tuning
* Building interactive AI interfaces with Gradio

## Future Improvements

* Support for multiple document collections
* Better source/reference display
* Conversation memory
* More advanced retrieval and reranking
* Cloud deployment

## Author

**Youssef Mahmoud**

Computer Engineering Graduate
Arab Academy for Science, Technology & Maritime Transport
VOIS Egypt
