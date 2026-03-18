# Guardrails

## What it is
Guardrails are mechanisms that constrain model inputs, outputs, or actions to keep behavior within policy and safety boundaries.

## Why it matters
Base models are probabilistic. Guardrails reduce the chance that unsafe or invalid behavior reaches users or downstream systems.

## How it works
Guardrails can act before generation, during generation, or after generation. Examples include policy classifiers, structured output validators, tool allowlists, content filters, prompt shields, and human approval for risky actions.

## Key components / parameters
- Policy definitions.
- Detection or validation layer.
- Action policy on failure.
- Human escalation path.
- Audit logging.

## Trade-offs
- Strong guardrails improve safety but can block legitimate use.
- Layered controls are safer but raise latency and complexity.
- Post-generation filters are easier to add but act later.

## Where it is used in system design
In assistants, agents, moderation systems, enterprise copilots, and regulated workflows.

## Common mistakes
- Relying on one guardrail only.
- Using vague policies that cannot be enforced.
- Forgetting action-layer controls for tools.

## Metrics / how to evaluate
- Policy violation rate.
- False-positive block rate.
- Unsafe action prevention rate.
- Review escalation volume.

## Interview questions
- Where should guardrails sit in an AI stack?
- Why are output filters alone not enough for agents?
- How do you measure guardrail quality?

## Related topics
- [Prompt Injection](./prompt-injection.md)
- [Fallback Strategies](../07-scalability-and-reliability/fallback-strategies.md)
- [Prompt Engineering in Architecture](../02-llm-systems/prompt-engineering-in-architecture.md)

## TODO / Deep dive
- Policy architecture patterns.
- Guardrails for tool execution.
- Human review workflows.
