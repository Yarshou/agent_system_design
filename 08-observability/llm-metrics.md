# LLM Metrics

## What it is
LLM metrics are measurements specific to language-model systems beyond standard infrastructure metrics.

## Why it matters
CPU, memory, and uptime do not explain whether model behavior is useful, safe, or cost-effective.

## How it works
Teams combine operational metrics such as time to first token and tokens per second with product metrics such as groundedness, refusal quality, tool-call success, and structured-output validity. The metric set should reflect the actual user task rather than generic model benchmarks.

## Key components / parameters
- Latency metrics.
- Token usage metrics.
- Quality metrics.
- Safety metrics.
- Business outcome metrics.

## Trade-offs
- Rich quality metrics improve visibility but require labeling effort.
- Automated judges scale better but can be unreliable.
- Too many metrics dilute focus.

## Where it is used in system design
In model evaluation, incident detection, rollout decisions, and cost-performance tuning.

## Common mistakes
- Tracking only latency and uptime.
- Using one metric as a proxy for all quality.
- Ignoring task segmentation.

## Metrics / how to evaluate
Examples: time to first token, tokens per second, grounded answer rate, tool success rate, refusal accuracy, and cost per completed task.

## Interview questions
- What should be monitored for an LLM assistant besides latency?
- Why are business metrics part of LLM observability?
- How do you measure quality in production?

## Related topics
- [Metrics, Logs, and Traces](./metrics-logs-traces.md)
- [RAG Evaluation](../03-rag/rag-evaluation.md)
- [SLA, SLO, and SLI Basics](../01-foundations/sla-slo-sli-basics.md)

## TODO / Deep dive
- Metric sets by product type.
- Human review integration.
- Metric design for tool-using agents.
