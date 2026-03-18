# ANN vs Exact Search

## What it is
This topic compares exact nearest-neighbor search with approximate nearest-neighbor search for vector retrieval.

## Why it matters
The choice determines search quality, latency, and infrastructure cost. Most production vector systems use ANN because exact search does not scale well.

## How it works
Exact search compares the query vector against all candidate vectors and returns the mathematically nearest results. ANN uses indexing structures that avoid scanning everything, which makes search faster but may miss some true nearest neighbors. The right choice depends on corpus size, latency targets, and quality tolerance.

## Key components / parameters
- Corpus size.
- Recall target.
- Query latency target.
- Memory budget.
- Update frequency.

## Trade-offs
- Exact search maximizes accuracy but scales poorly.
- ANN reduces latency and cost but sacrifices some recall.
- Small datasets may not justify ANN complexity.

## Where it is used in system design
In RAG search layers, recommendation retrieval, semantic search, and deduplication systems.

## Common mistakes
- Assuming ANN is always necessary.
- Not measuring recall loss explicitly.
- Ignoring update and rebuild cost.

## Metrics / how to evaluate
- Recall at k.
- Query latency.
- Memory usage.
- Index build time.

## Interview questions
- When is exact search still reasonable?
- Why is ANN the common production choice?
- How do you decide acceptable recall loss?

## Related topics
- [HNSW](./hnsw.md)
- [IVF](./ivf.md)
- [Retrieval Methods](../03-rag/retrieval-methods.md)

## TODO / Deep dive
- ANN families beyond HNSW and IVF.
- Recall-latency tuning examples.
- Workload-based index selection.
