# RAG-Powered Component Specification Assistant

An end-to-end Retrieval-Augmented Generation (RAG) workflow that allows users to query technical component specifications from PDF datasheets.

Built with n8n, Groq, Hugging Face embeddings, and Qdrant.

## Architecture

PDF Datasheet
    ↓
PDF Extraction
    ↓
Recursive Text Splitting
    ↓
Hugging Face Embeddings
    ↓
Qdrant Vector Database
    ↓
Semantic Retrieval
    ↓
Groq LLM
    ↓
Grounded Answer

## Features

- PDF datasheet ingestion
- Automatic document extraction
- Recursive text chunking
- Vector embeddings
- Qdrant vector storage
- Semantic similarity search
- Groq-powered response generation
- Chat-based technical queries
- Context-grounded answers
- Hallucination-resistant responses when information is unavailable

## Tech Stack

- n8n
- Groq
- Hugging Face
- Qdrant
- Retrieval-Augmented Generation (RAG)
- Vector Embeddings
- PDF Processing

## Example

User:

"What is the operating voltage of the AXC-1200?"

Assistant:

"The AXC-1200 accepts an operating range from 12 V DC to 24 V DC."

The answer is generated using information retrieved from the indexed datasheet.

## Workflow

The workflow consists of two main pipelines.

### 1. Document Ingestion

PDF Upload
→ Extract PDF
→ Text Splitter
→ Hugging Face Embeddings
→ Qdrant

### 2. Question Answering

User Question
→ RAG Agent
→ Qdrant Semantic Search
→ Retrieved Context
→ Groq LLM
→ Final Answer

## Project Purpose

This project demonstrates how technical documentation can be converted into a searchable knowledge base and queried using natural language through a RAG architecture.

## Author

Sargunan C
