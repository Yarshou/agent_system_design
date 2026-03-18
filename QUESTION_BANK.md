# Question Bank

## Foundations
- How do you clarify ambiguous product requirements in an AI system design interview?
- Which non-functional requirements matter most for an internal copilot versus a customer-facing assistant?
- How would you identify the bottleneck in a slow inference pipeline?

## LLM Systems
- Why are prefill and decode treated differently in serving optimization?
- What problem does KV cache solve, and what does it cost?
- When should you use dynamic batching?

## RAG and Search
- How do chunking strategy and embedding choice affect answer quality?
- What is the difference between retrieval and reranking?
- When is metadata filtering essential?

## Fine-Tuning
- When is fine-tuning a better choice than RAG?
- What are the practical benefits of LoRA and QLoRA?
- How would you evaluate a preference-tuned model before rollout?

## Production Systems
- How do you design for bursty traffic without overprovisioning?
- What should be monitored in an LLM product besides latency and uptime?
- How would you design fallback behavior when the primary model is unavailable?

## Security and Governance
- How does prompt injection differ from classic input validation failures?
- What controls reduce the risk of data leakage in AI systems?
- What does AI governance add beyond security?

## Practice advice
- Answer in layers: requirements, high-level design, detailed components, trade-offs, failure modes, and metrics.
- Use the files in [interview](./interview/README.md) to turn these questions into structured responses.
