# Embedding Models

## What it is
Embedding models convert text or other data into vectors that make similarity search possible.

## Why it matters
Retriever quality depends heavily on the embedding space. A poor embedding model can limit the whole RAG system even if the generator is strong.

## How it works
The model maps each chunk and query into a dense vector space where semantically related items are close together. At search time, the system compares vectors with distance metrics such as cosine similarity or dot product. Domain tuning, multilingual support, and input length limits all affect usefulness.

## Key components / parameters
- Embedding dimension.
- Supported languages or domains.
- Maximum input length.
- Similarity metric.
- Update and versioning strategy.

## Trade-offs
- Larger embeddings may improve quality but increase storage and latency.
- Domain-specific models help niche corpora but reduce generality.
- Changing models requires re-embedding data.

## Where it is used in system design
In semantic search, hybrid retrieval, recommendations, and clustering.

## Common mistakes
- Choosing embeddings only by benchmark rank.
- Ignoring multilingual or domain mismatch.
- Mixing embedding versions in one index.

## Metrics / how to evaluate
- Recall at k.
- NDCG or ranking quality.
- Storage cost.
- Query latency.

## Interview questions
- What makes a good embedding model for enterprise search?
- Why is embedding versioning important?
- When should you prefer hybrid retrieval over dense-only retrieval?

## Related topics
- [Retrieval Methods](./retrieval-methods.md)
- [ANN vs Exact Search](../04-vector-databases/ann-vs-exact.md)
- [Recommendation System](../10-design-patterns/recommendation-system.md)

## TODO / Deep dive
- Embedding benchmark interpretation.
- Version migration strategies.
- Domain adaptation approaches.
