# HNSW

## What it is
HNSW, or Hierarchical Navigable Small World, is a graph-based ANN index for fast vector search.

## Why it matters
It is widely used because it often delivers strong recall with low latency, especially for read-heavy workloads.

## How it works
Vectors are organized into a multi-layer graph. Search starts at higher, coarse layers and descends toward closer neighbors in lower layers. During indexing, each vector connects to selected nearby points, creating a navigable graph structure that supports fast approximate traversal.

## Key components / parameters
- `M` or connectivity level.
- Build-time search width.
- Query-time search width.
- Index memory footprint.
- Insert/update behavior.

## Trade-offs
- Strong recall usually comes with high memory usage.
- Build times can be expensive.
- Frequent heavy updates are less convenient than static or slowly changing corpora.

## Where it is used in system design
In semantic search and RAG systems that prioritize low-latency reads over minimal memory use.

## Common mistakes
- Using default parameters without measurement.
- Ignoring memory overhead.
- Expecting ideal behavior under heavy mutation.

## Metrics / how to evaluate
- Recall at k.
- Query latency.
- Memory per vector.
- Build or insertion cost.

## Interview questions
- Why is HNSW popular in vector search?
- What happens when you increase graph connectivity?
- When is HNSW a poor fit?

## Related topics
- [ANN vs Exact Search](./ann-vs-exact.md)
- [IVF](./ivf.md)
- [Quantization](./quantization.md)

## TODO / Deep dive
- Parameter tuning intuition.
- Update-heavy workload considerations.
- Memory sizing shortcuts.
