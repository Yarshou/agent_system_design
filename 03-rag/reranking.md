# Reranking

## What it is
Reranking is a second-stage ranking step that refines an initial retrieved candidate set using a stronger but more expensive model.

## Why it matters
Initial retrieval optimizes speed and recall. Reranking improves precision so the prompt contains better evidence.

## How it works
The retriever returns a candidate pool, often top 20 to 200 items. A reranker then scores query-document pairs more carefully, usually with cross-encoding or deeper interaction between the query and text. The system keeps only the best few chunks for generation.

## Key components / parameters
- Candidate pool size.
- Reranker model type.
- Final top-n cutoff.
- Latency budget.
- Feature fusion strategy.

## Trade-offs
- Better ranking improves answer quality but adds latency.
- Large candidate pools help recall but raise reranking cost.
- Heavy rerankers may be too slow for real-time use.

## Where it is used in system design
In high-precision search, enterprise QA, legal or policy assistants, and recommendation ranking pipelines.

## Common mistakes
- Reranking too few candidates.
- Using reranking to compensate for a broken retriever.
- Ignoring latency impact on interactive flows.

## Metrics / how to evaluate
- Precision at top-n.
- NDCG.
- End-to-end answer faithfulness.
- Added latency.

## Interview questions
- Why separate retrieval and reranking?
- How large should the candidate pool be?
- When is reranking not worth the latency?

## Related topics
- [Retrieval Methods](./retrieval-methods.md)
- [RAG Evaluation](./rag-evaluation.md)
- [Bottleneck Analysis](../01-foundations/bottleneck-analysis.md)

## TODO / Deep dive
- Cross-encoder versus bi-encoder choices.
- Learned fusion with metadata features.
- Reranker failure analysis.
