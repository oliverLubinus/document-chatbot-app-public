# Configuration Guide

## Main Options
- `requirements.txt`: Python dependencies
- `Dockerfile`: Container setup
- API keys: Set via environment variables for OpenAI, Pinecone, Telegram
- Pinecone settings: Index name, dimensions, etc.

## Effects
- Changing vector DB settings affects search quality and speed
- LLM provider changes affect response quality and cost
- Rate limit settings control API usage
