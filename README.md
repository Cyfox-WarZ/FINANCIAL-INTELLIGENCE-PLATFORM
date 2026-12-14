# Financial Intelligence Platform

🚀 **[Open the live Streamlit demo](https://financial-rag-engine-u8pxfc6k7dcqjjshxkjgwp.streamlit.app/)**

An evidence-grounded financial research system for exploring SEC Form 10-K filings. The platform combines hybrid retrieval-augmented generation (RAG), a Redis cache-aside API gateway, and Model Context Protocol (MCP) tools.

## Repositories

| Component | Repository | Purpose |
|---|---|---|
| Research engine | [FINANCIAL-RAG-ENGINE](https://github.com/Cyfox-WarZ/FINANCIAL-RAG-ENGINE) | Filing ingestion, hybrid retrieval, reranking, financial table handling, grounded answers and citations |
| API cache | [REDIS-API-CACHE](https://github.com/Cyfox-WarZ/REDIS-API-CACHE) | FastAPI cache-aside gateway with HIT, MISS and BYPASS behavior |
| MCP adapter | [FINANCIAL-MCP-SERVER](https://github.com/Cyfox-WarZ/FINANCIAL-MCP-SERVER) | MCP stdio tools that expose filing metadata and financial queries |

## Research coverage

The indexed dataset covers five companies—Apple (AAPL), Alphabet (GOOGL), Microsoft (MSFT), NVIDIA (NVDA) and Meta (META)—across 15 SEC Form 10-K filings for fiscal years 2023–2025. The stored index contains 10,668 chunks.

## Request flow

1. The RAG engine extracts filing text and tables, creates page-aware chunks and embeddings, and indexes the material for retrieval.
2. A query uses dense and lexical retrieval, rank fusion and cross-encoder reranking, with financial-table handling for supported statement metrics.
3. The generator produces an answer grounded in retrieved filing evidence and returns source citations.
4. The Redis gateway caches eligible responses and reports cache status through the `X-Cache` header.
5. The MCP server exposes filing discovery and financial-query tools to compatible MCP clients.

## Technology

- **Retrieval:** PyMuPDF, BAAI/bge-small-en-v1.5, FAISS and BM25
- **Reranking:** MS-MARCO cross-encoder
- **Generation:** Gemini
- **API and interface:** FastAPI and Streamlit
- **Caching:** Redis
- **Tool integration:** Model Context Protocol

## Verification notes

Test counts, benchmark results and evaluation figures are reported in the individual repositories from their stored project metrics. They are not a claim that every test or benchmark was rerun when this overview was written. Local Redis benchmark measurements should be interpreted as local-environment results, not hosted-cloud latency guarantees.

## Start here

- [Launch the live Streamlit application](https://financial-rag-engine-u8pxfc6k7dcqjjshxkjgwp.streamlit.app/)
- [Read the RAG engine documentation](https://github.com/Cyfox-WarZ/FINANCIAL-RAG-ENGINE)
- [Read the Redis gateway documentation](https://github.com/Cyfox-WarZ/REDIS-API-CACHE)
- [Read the MCP server documentation](https://github.com/Cyfox-WarZ/FINANCIAL-MCP-SERVER)
