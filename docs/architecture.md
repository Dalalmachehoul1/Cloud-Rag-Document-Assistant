# System Architecture

## Overview

The project follows a modular RAG architecture.

## Main Components

1. Streamlit: User interface.
2. FastAPI: Backend API.
3. AWS S3: Document storage.
4. AWS Lambda: Serverless document processing.
5. Sentence Transformers: Text embeddings.
6. ChromaDB: Vector storage.
7. Ollama: Local LLM inference.

## Main Workflow

PDF Upload
    ↓
AWS S3
    ↓
AWS Lambda
    ↓
Text Extraction
    ↓
Text Chunking
    ↓
Embedding Generation
    ↓
ChromaDB
    ↓
Semantic Retrieval
    ↓
Ollama (LLM)
    ↓
Generated Answer