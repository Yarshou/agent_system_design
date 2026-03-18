# SLA, SLO, and SLI Basics

## What it is
SLIs are measurements, SLOs are internal targets on those measurements, and SLAs are external commitments tied to consequences.

## Why it matters
These terms are often used loosely. In AI systems, unclear reliability language leads to bad expectations between engineering, product, and customers.

## How it works
Choose an SLI that captures meaningful behavior such as successful response rate, P95 latency, or grounded-answer rate. Set an SLO that reflects what the team aims to deliver. Only define an SLA when there is a business commitment and support process behind it.

## Key components / parameters
- Indicator definition.
- Measurement window.
- Target value.
- Error budget.
- Escalation or remediation path.

## Trade-offs
- Tight SLOs improve user experience but reduce release flexibility.
- Too many SLIs create noise and weak ownership.

## Where it is used in system design
For reliability planning, alerting thresholds, rollout policy, and customer contracts.

## Common mistakes
- Confusing SLOs with SLAs.
- Tracking metrics that do not reflect user value.
- Ignoring quality-related indicators for AI outputs.

## Metrics / how to evaluate
Relevant examples include uptime, timeout rate, grounded response rate, retrieval hit rate, and cost per request.

## Interview questions
- What is a good SLI for a RAG assistant?
- Why should every SLO not become an SLA?
- How do error budgets influence rollout speed?

## Related topics
- [Non-Functional Requirements](./non-functional-requirements.md)
- [LLM Metrics](../08-observability/llm-metrics.md)
- [Alerting](../08-observability/alerting.md)

## TODO / Deep dive
- Example SLIs for generative products.
- Error budget policies for model releases.
- SLA design for enterprise AI platforms.
