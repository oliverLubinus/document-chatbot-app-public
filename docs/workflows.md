# Workflows

## Document Ingestion
- Upload or provide document
- Document is split into chunks
- Chunks are embedded and stored in Pinecone

## Query Handling
- User submits query
- Query is embedded
- Semantic search retrieves relevant chunks
- LLM generates response

## Telegram Bot
- Receives user messages
- Forwards to API for processing
- Returns generated response
