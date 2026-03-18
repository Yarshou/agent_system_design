# Retrieval Methods

## What it is
Retrieval methods are the algorithms used to find relevant items for a query, including lexical, dense, sparse, and hybrid approaches.

## Why it matters
Retrieval quality sets the ceiling for grounded generation. If the right evidence is not retrieved, the model cannot reliably answer.

## How it works
Lexical retrieval matches terms directly. Dense retrieval matches embeddings. Sparse learned retrieval keeps term-like interpretability with learned weights. Hybrid retrieval combines signals and often performs best across diverse queries. Query rewriting or expansion can improve all of these methods.

## Key components / parameters
- Query representation.
- Scoring function.
- Top-k selection.
- Fusion strategy.
- Filter constraints.

## Trade-offs
- Lexical retrieval is interpretable but brittle to wording changes.
- Dense retrieval generalizes better but can miss exact identifiers.
- Hybrid retrieval is stronger but more complex.

## Where it is used in system design
In RAG, enterprise search, catalog discovery, and recommendation recall stages.

## Common mistakes
- Relying on one retrieval style for all queries.
- Ignoring filters such as tenant or permission boundaries.
- Not handling exact-match cases separately.

## Metrics / how to evaluate
- Recall at k.
- Precision at k.
- Mean reciprocal rank.
- Latency under realistic filters.

## Interview questions
- Why is hybrid retrieval often a strong default?
- When does lexical retrieval outperform dense retrieval?
- How do filters change retrieval design?

## Related topics
- [Reranking](./reranking.md)
- [Metadata Filtering](../04-vector-databases/metadata-filtering.md)
- [ANN vs Exact Search](../04-vector-databases/ann-vs-exact.md)

## TODO / Deep dive
- Fusion algorithms.
- Query rewriting strategies.
- Retrieval tuning by query class.
