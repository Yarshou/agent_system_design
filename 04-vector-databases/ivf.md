# IVF

## What it is
IVF, or inverted file indexing, groups vectors into clusters and searches only a subset of those clusters at query time.

## Why it matters
It reduces search work significantly and is often combined with compression methods for large-scale vector systems.

## How it works
During indexing, the system learns centroids and assigns each vector to one or more clusters. At query time, it finds the nearest centroids and searches only vectors in those partitions. The number of clusters searched controls the recall-latency balance.

## Key components / parameters
- Number of centroids.
- Probes per query.
- Assignment policy.
- Residual encoding option.
- Rebuild strategy.

## Trade-offs
- Fewer probes improve speed but reduce recall.
- More clusters reduce local scan size but complicate management.
- IVF is often more memory-efficient than graph-heavy indexes.

## Where it is used in system design
In large vector collections where memory efficiency matters and approximate search is acceptable.

## Common mistakes
- Poor centroid count selection.
- Not tuning probe count for recall targets.
- Ignoring distribution drift over time.

## Metrics / how to evaluate
- Recall at k.
- Query latency.
- Memory usage.
- Rebuild frequency.

## Interview questions
- How does IVF achieve speedups?
- What does probe count control?
- When might IVF be preferable to HNSW?

## Related topics
- [ANN vs Exact Search](./ann-vs-exact.md)
- [HNSW](./hnsw.md)
- [Quantization](./quantization.md)

## TODO / Deep dive
- IVF variants.
- Cluster drift management.
- Parameter tuning workflows.
