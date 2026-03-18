# Data Leakage

## What it is
Data leakage is the unintended exposure of sensitive, private, or restricted information through model inputs, outputs, logs, retrieval, or training artifacts.

## Why it matters
AI systems often handle rich context. A single leak can create legal, security, and trust failures.

## How it works
Leakage can happen through over-broad retrieval, prompt logging, poor tenant isolation, weak redaction, or models repeating sensitive content from context or training. The risk grows when systems aggregate many data sources without clear access boundaries.

## Key components / parameters
- Data classification.
- Access control.
- Logging and retention policy.
- Redaction strategy.
- Tenant isolation.

## Trade-offs
- Rich context improves usefulness but increases exposure risk.
- Broad logging helps debugging but raises leakage risk.
- Strict isolation improves safety but may reduce system convenience.

## Where it is used in system design
In enterprise assistants, healthcare and finance systems, multi-tenant RAG, and compliance-heavy products.

## Common mistakes
- Logging raw prompts and responses by default.
- Weak filter enforcement in retrieval.
- Treating internal systems as low risk.

## Metrics / how to evaluate
- Leakage incident count.
- Access-control violation rate.
- Redaction coverage.
- Sensitive-data detection rate.

## Interview questions
- Where can leakage occur in a RAG pipeline?
- How do logs create privacy risk?
- What controls are most important in multi-tenant systems?

## Related topics
- [Metadata Filtering](../04-vector-databases/metadata-filtering.md)
- [Metrics, Logs, and Traces](../08-observability/metrics-logs-traces.md)
- [AI Governance](./ai-governance.md)

## TODO / Deep dive
- Data classification models.
- Retrieval-time authorization patterns.
- Logging redaction policies.
