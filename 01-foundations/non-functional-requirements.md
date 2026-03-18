# Non-Functional Requirements

## What it is
Non-functional requirements describe how a system should behave, not just what it should do. In AI systems this usually includes latency, uptime, cost, privacy, scalability, and quality consistency.

## Why it matters
AI products are often acceptable functionally but fail operationally. A chatbot that answers correctly but takes 20 seconds or leaks sensitive context is not viable.

## How it works
After defining core functionality, rank the operational constraints. Decide which dimensions are strict, flexible, or competing. For example, customer-facing support may prioritize latency and safety, while internal analysis tools may tolerate slower responses in exchange for accuracy.

## Key components / parameters
- Latency targets.
- Throughput and peak concurrency.
- Availability and durability goals.
- Cost per request or per user.
- Security, privacy, and compliance needs.
- Explainability and auditability requirements.

## Trade-offs
- Lower latency often raises cost.
- Stronger safety controls can reduce flexibility.
- Higher availability increases operational complexity.

## Where it is used in system design
To choose model size, serving strategy, fallback behavior, observability depth, and governance controls.

## Common mistakes
- Treating all non-functional requirements as equally important.
- Forgetting cost constraints.
- Ignoring operational needs until the end.

## Metrics / how to evaluate
- P95 latency.
- Availability percentage.
- Cost per successful task.
- Policy violation rate.

## Interview questions
- Which non-functional requirements usually dominate AI assistants?
- How do you prioritize latency versus answer quality?
- What changes when the system is internal-only?

## Related topics
- [SLA, SLO, and SLI Basics](./sla-slo-sli-basics.md)
- [Load Balancing](../07-scalability-and-reliability/load-balancing.md)
- [Alerting](../08-observability/alerting.md)

## TODO / Deep dive
- NFR examples for different AI products.
- Cost-quality-latency prioritization frameworks.
- Compliance-driven architecture choices.
