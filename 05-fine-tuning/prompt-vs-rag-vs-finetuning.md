# Prompt vs RAG vs Fine-Tuning

## What it is
A decision framework for choosing between prompt-only solutions, retrieval-augmented generation, and model fine-tuning.

## Why it matters
Teams often jump to fine-tuning when the problem is actually missing knowledge, weak prompting, or poor retrieval.

## How it works
Prompting changes instructions without changing model weights. RAG adds external knowledge at runtime. Fine-tuning changes the model behavior itself. The correct choice depends on whether the gap is knowledge freshness, output format control, domain behavior, or task specialization.

## Key components / parameters
- Type of problem: knowledge or behavior.
- Data availability.
- Update frequency.
- Latency and cost budget.
- Evaluation readiness.

## Trade-offs
- Prompting is fastest but least durable.
- RAG improves knowledge grounding but adds system complexity.
- Fine-tuning improves behavior but adds training and governance burden.

## Where it is used in system design
During solution selection for copilots, assistants, extraction systems, and domain workflows.

## Common mistakes
- Using fine-tuning to solve stale knowledge.
- Using RAG when the issue is output style or policy adherence.
- Ignoring lifecycle cost.

## Metrics / how to evaluate
- Task success rate.
- Cost per request.
- Update turnaround time.
- Regression risk.

## Interview questions
- When is RAG clearly better than fine-tuning?
- What problems can prompting solve alone?
- How do you decide between behavior change and knowledge injection?

## Related topics
- [RAG Overview](../03-rag/rag-overview.md)
- [LoRA](./lora.md)
- [Prompt Engineering in Architecture](../02-llm-systems/prompt-engineering-in-architecture.md)

## TODO / Deep dive
- Decision trees by product type.
- Cost comparison examples.
- Hybrid strategies that combine all three.
