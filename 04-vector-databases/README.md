# Vector Databases

This section focuses on the retrieval infrastructure behind similarity search. The emphasis is on the practical choices that affect recall, latency, filtering, and memory use rather than vendor-specific features.

## Main topics
- Exact versus approximate search.
- HNSW and IVF indexing families.
- Quantization as a memory and cost lever.
- Metadata filtering for real-world constraints.

## Why it matters
A strong RAG system can fail if vector search design is slow, inaccurate, or hard to filter. These topics connect directly to [03-rag](../03-rag/README.md).
