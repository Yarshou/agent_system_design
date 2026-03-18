# Fallback Strategies

## What it is
Fallback strategies define what the system does when the preferred path fails, degrades, or becomes too expensive.

## Why it matters
AI systems often depend on multiple fragile components. Fallbacks can preserve usefulness when full quality is unavailable.

## How it works
The system detects failure or degradation and routes to an alternative path such as a smaller model, cached answer, retrieval-only response, human handoff, or delayed processing. Good fallback design keeps behavior explicit and aligned with product expectations.

## Key components / parameters
- Failure detection trigger.
- Fallback hierarchy.
- User-visible behavior.
- Cost threshold.
- Recovery condition.

## Trade-offs
- Rich fallback trees improve resilience but increase complexity.
- Smaller fallback models reduce cost but may reduce quality.
- Silent fallback can protect uptime but hide degraded behavior.

## Where it is used in system design
In customer support bots, agent platforms, multi-model APIs, and high-availability enterprise systems.

## Common mistakes
- No clear threshold for switching paths.
- Fallbacks that violate policy or context assumptions.
- Hiding degraded mode from users when transparency matters.

## Metrics / how to evaluate
- Fallback activation rate.
- Success rate in degraded mode.
- User satisfaction after fallback.
- Recovery time.

## Interview questions
- What fallback options exist for an LLM assistant?
- When should users be told the system degraded?
- How do you evaluate fallback quality?

## Related topics
- [Load Balancing](./load-balancing.md)
- [Alerting](../08-observability/alerting.md)
- [Guardrails](../09-security-and-governance/guardrails.md)

## TODO / Deep dive
- Fallback trees by product type.
- Degraded-mode UX patterns.
- Cost-triggered fallback design.
