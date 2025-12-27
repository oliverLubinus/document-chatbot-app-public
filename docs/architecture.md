# System Architecture

## Overview
The Simple Document RAG system is organized into modular layers:
- **API Layer**: Handles user requests and routes them to services.
- **Service Layer**: Manages business logic, document processing, and LLM interactions.
- **Model Layer**: Defines data structures for chat, embeddings, and Pinecone operations.
- **Vector Database**: Stores document embeddings for semantic search.

## Data Flow
1. User submits a query via API or Telegram bot.
2. Query is embedded and searched in Pinecone.
3. Relevant document chunks are retrieved.
4. LLM generates a response using retrieved context.
5. Response is returned to the user.

## Diagram
Add diagrams to the `images/` folder and reference here.
