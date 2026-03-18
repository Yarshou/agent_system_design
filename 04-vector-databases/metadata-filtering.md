# Metadata Filtering

## What it is
Metadata filtering restricts vector search to items that satisfy structured conditions such as tenant, region, time range, document type, or access policy.

## Why it matters
Similarity alone is not enough in production. Systems must return results that are both relevant and allowed.

## How it works
Each vector is stored with structured attributes. At query time, the engine first filters candidates, or combines filtering with ANN traversal, and then applies similarity ranking within the allowed subset. Good filter design often matters as much as raw vector quality.

## Key components / parameters
- Filterable attributes.
- Index support for filters.
- Cardinality of metadata fields.
- Access-control mapping.
- Query planner behavior.

## Trade-offs
- Rich filtering improves correctness but can hurt latency.
- High-cardinality filters may reduce ANN efficiency.
- Complex permissions increase implementation burden.

## Where it is used in system design
In multi-tenant enterprise search, policy assistants, region-specific knowledge systems, and time-bounded retrieval.

## Common mistakes
- Treating filters as an afterthought.
- Forgetting authorization constraints.
- Not testing sparse subsets.

## Metrics / how to evaluate
- Filtered query latency.
- Recall under filter conditions.
- Access-control violation rate.
- Result freshness by metadata window.

## Interview questions
- Why can filters break naive ANN assumptions?
- How does multi-tenancy change vector search design?
- What should be tested besides unfiltered retrieval quality?

## Related topics
- [Retrieval Methods](../03-rag/retrieval-methods.md)
- [Data Leakage](../09-security-and-governance/data-leakage.md)
- [AI Governance](../09-security-and-governance/ai-governance.md)

## TODO / Deep dive
- Authorization-aware retrieval patterns.
- Filter pushdown strategies.
- High-cardinality filter tuning.
