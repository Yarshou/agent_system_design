# RAG Overview

## What it is
Retrieval-augmented generation combines a language model with a retrieval layer so responses can use external knowledge at runtime.

## Why it matters
RAG improves factual grounding and knowledge freshness without retraining the base model every time data changes.

## How it works
A user query is transformed into a search representation, relevant documents are retrieved, optionally reranked, and packed into the prompt. The model then generates an answer using both user input and retrieved context. Strong RAG systems also cite sources, filter access, and evaluate retrieval quality separately from generation quality.

## Key components / parameters
- Query rewriting.
- Chunking and embeddings.
- Retriever and index.
- Reranker.
- Prompt assembly.

## Trade-offs
- Better grounding adds system complexity.
- More retrieved context increases latency and token cost.
- Weak retrieval can make the model appear worse than it is.

## Where it is used in system design
In enterprise search, internal copilots, support assistants, and document-heavy workflows.

## Common mistakes
- Treating RAG as a single model feature.
- Skipping evaluation of retrieval alone.
- Retrieving too much context.

## Metrics / how to evaluate
- Retrieval recall.
- Context precision.
- Answer faithfulness.
- Citation usefulness.

## Interview questions
- When is RAG preferable to fine-tuning?
- What are the main failure points in a RAG pipeline?
- Why should retrieval and generation be evaluated separately?

## Related topics
- [Chunking Strategies](./chunking-strategies.md)
- [Retrieval Methods](./retrieval-methods.md)
- [RAG System](../10-design-patterns/rag-system.md)

## TODO / Deep dive
- End-to-end architecture variants.
- Multi-hop RAG patterns.
- Access-controlled retrieval design.
