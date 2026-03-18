# Chunking Strategies

## What it is
Chunking is the process of splitting documents into smaller units for embedding, indexing, and retrieval.

## Why it matters
Chunk size and boundaries strongly affect recall, relevance, citation quality, and prompt efficiency.

## How it works
Documents can be split by fixed length, sentence boundaries, headings, semantic similarity, or sliding windows with overlap. The goal is to keep each chunk coherent enough to answer a query while avoiding chunks that are too large to retrieve efficiently or too small to preserve meaning.

## Key components / parameters
- Chunk size.
- Overlap size.
- Boundary strategy.
- Metadata carried with each chunk.
- Parent-child document mapping.

## Trade-offs
- Small chunks improve targeting but may lose context.
- Large chunks preserve context but reduce retrieval precision.
- Overlap helps continuity but increases index size.

## Where it is used in system design
In document QA, policy assistants, code search, and knowledge-heavy chat systems.

## Common mistakes
- Using one chunk size for all content types.
- Ignoring document structure.
- Not storing enough metadata for reconstruction.

## Metrics / how to evaluate
- Retrieval precision at top-k.
- Context redundancy.
- Citation completeness.
- Token cost per answer.

## Interview questions
- How do you choose chunk size for a legal corpus?
- Why is overlap useful?
- What problems appear when chunks are too small?

## Related topics
- [Embedding Models](./embedding-models.md)
- [Retrieval Methods](./retrieval-methods.md)
- [Context Window Management](../02-llm-systems/context-window-management.md)

## TODO / Deep dive
- Chunking by content type.
- Parent-child retrieval patterns.
- Chunk quality debugging workflows.
