# RAG Evaluation

## What it is
RAG evaluation measures how well a retrieval-augmented system retrieves useful evidence and generates grounded answers.

## Why it matters
End-to-end quality can fail for different reasons. Evaluation helps isolate whether the issue is chunking, embeddings, ranking, prompting, or model behavior.

## How it works
Split evaluation into layers: retrieval quality, context quality, answer quality, and business outcome. Use offline datasets for fast iteration and online feedback for real behavior. Human review is often needed for faithfulness, citation quality, and usefulness.

## Key components / parameters
- Test set coverage.
- Retrieval labels.
- Faithfulness criteria.
- Human review rubric.
- Online feedback loop.

## Trade-offs
- Offline evaluation is cheap but incomplete.
- Human judgment is informative but slow.
- End-to-end scores can hide subsystem failures.

## Where it is used in system design
During launch readiness, retriever tuning, prompt revisions, and regression testing.

## Common mistakes
- Measuring only answer fluency.
- Not testing permissioned or filtered retrieval paths.
- Using synthetic evaluation data without validation.

## Metrics / how to evaluate
- Recall at k.
- Groundedness or faithfulness.
- Citation correctness.
- User task success rate.

## Interview questions
- Why should RAG be evaluated in layers?
- What does a good RAG test set include?
- How do online and offline evaluation complement each other?

## Related topics
- [RAG Overview](./rag-overview.md)
- [Reranking](./reranking.md)
- [A/B Testing](../06-mlops/ab-testing.md)

## TODO / Deep dive
- Evaluation set construction.
- Human review guidelines.
- Hallucination taxonomy for RAG systems.
