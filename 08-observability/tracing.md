# Tracing

## What it is
Tracing captures the full path of a request across services and internal stages with timing and metadata attached to each step.

## Why it matters
Distributed AI systems fail in layered ways. Traces reveal whether latency or errors come from retrieval, inference, tools, network calls, or policy checks.

## How it works
A request gets a trace identifier that propagates across services. Each stage emits spans with timing, status, and structured metadata. In AI systems, spans often include retrieval count, prompt version, model ID, tool invocations, and guardrail actions.

## Key components / parameters
- Trace and span IDs.
- Stage instrumentation.
- Propagation strategy.
- Sampling rules.
- Sensitive-data redaction.

## Trade-offs
- Deep traces improve debugging but raise cost and privacy concerns.
- Full sampling is ideal for incidents but expensive at scale.
- Overloaded span metadata can become noisy.

## Where it is used in system design
In RAG pipelines, tool-using agents, multi-service inference platforms, and incident response.

## Common mistakes
- Not propagating context across async boundaries.
- Missing model and retrieval metadata.
- Logging sensitive prompt data into traces.

## Metrics / how to evaluate
- Trace coverage.
- Root-cause resolution time.
- Sampling effectiveness.
- Span completeness.

## Interview questions
- What spans would you include in a RAG request trace?
- Why are traces useful beyond logs?
- How do async jobs complicate tracing?

## Related topics
- [Metrics, Logs, and Traces](./metrics-logs-traces.md)
- [Bottleneck Analysis](../01-foundations/bottleneck-analysis.md)
- [Agentic System](../10-design-patterns/agentic-system.md)

## TODO / Deep dive
- Trace schemas for AI systems.
- Async propagation patterns.
- Trace sampling by risk tier.
