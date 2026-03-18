# Alerting

## What it is
Alerting is the practice of notifying teams when system behavior crosses thresholds that need human attention.

## Why it matters
AI incidents can damage trust quickly. Good alerting reduces time to detection without overwhelming teams with noise.

## How it works
Alerts are built on service, quality, safety, and cost signals. They should reflect symptoms users or the business care about, not only low-level infrastructure metrics. Effective alerting includes severity, owner, escalation path, and runbook guidance.

## Key components / parameters
- Trigger condition.
- Severity level.
- Ownership.
- Notification path.
- Runbook link.

## Trade-offs
- Sensitive thresholds catch issues early but create alert fatigue.
- Coarse alerts reduce noise but can miss fast failures.
- Too many technical alerts hide business-impacting problems.

## Where it is used in system design
Across inference, retrieval, cost control, abuse detection, and deployment monitoring.

## Common mistakes
- Alerting on every metric.
- No clear owner or runbook.
- Ignoring model-quality or safety regressions.

## Metrics / how to evaluate
- Alert precision.
- Time to acknowledge.
- Time to mitigate.
- Alert fatigue rate.

## Interview questions
- What should trigger an alert in an LLM product?
- Why are runbooks part of alert design?
- How do you reduce false positives without losing sensitivity?

## Related topics
- [SLA, SLO, and SLI Basics](../01-foundations/sla-slo-sli-basics.md)
- [Drift Detection](../06-mlops/drift-detection.md)
- [Fallback Strategies](../07-scalability-and-reliability/fallback-strategies.md)

## TODO / Deep dive
- Alert taxonomies for AI systems.
- Runbook design.
- Multi-signal alert correlation.
