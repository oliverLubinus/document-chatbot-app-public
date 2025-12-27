# Simple Document RAG

## Project Overview
Simple Document RAG is a lightweight, modular Retrieval-Augmented Generation (RAG) system for document-based chatbots. It enables users to query and interact with their documents using LLMs, leveraging semantic search and vector databases for relevant context retrieval.

## Feature List
- Document ingestion and embedding
- Semantic search using Pinecone
- Modular API and service layers
- Rate limiting for API usage
- Telegram bot integration
- Extensible architecture for new models and data sources

## Folder Structure (main simple-document-rag)
```
app/
  ├── api/
  ├── models/
  ├── services/
  ├── main.py
static/
tests/
requirements.txt
Dockerfile
```

## Technology Stack
- Python 3.11+
- FastAPI (API layer)
- Pinecone (vector database)
- OpenAI (LLM integration)
- Telegram Bot API
- Docker (containerization)

## Vision & Roadmap
- Improve modularity and extensibility
- Add support for more vector DBs
- Enhance UI/UX for document upload and chat
- Integrate more LLM providers
- Add advanced rate limiting and analytics
- Public documentation and community contributions

## Interested in more details?
- Contact: oliver.lubinus@gmail.com

---
Interested in more details? See the `docs/` folder for architecture, workflows, modules, configuration, and use cases.
