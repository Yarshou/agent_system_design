# A/B Testing

## What it is
A/B testing compares two or more system variants in live traffic to measure their effect on user or business outcomes.

## Why it matters
Offline evaluation is necessary but insufficient. Real users expose behaviors and trade-offs that static test sets miss.

## How it works
Traffic is split between variants such as different prompts, retrievers, models, or policies. The system measures outcome differences using predefined success metrics while controlling for bias, ramp-up risk, and safety limits. Rollout should be gradual for expensive or risky AI changes.

## Key components / parameters
- Variant assignment.
- Guardrail metrics.
- Primary success metric.
- Ramp policy.
- Stopping criteria.

## Trade-offs
- Online tests provide realism but require careful risk control.
- Large experiments improve confidence but consume time and traffic.
- Partial rollout reduces risk but slows learning.

## Where it is used in system design
For prompt updates, retriever changes, fine-tuned model launches, and UI-policy interactions.

## Common mistakes
- Running online tests without guardrails.
- Changing multiple variables without tracking them.
- Using weak success metrics.

## Metrics / how to evaluate
- Task completion rate.
- User satisfaction.
- Cost per successful task.
- Safety incident rate.

## Interview questions
- What should be measured in an AI A/B test besides click-through?
- Why are guardrail metrics essential?
- When should you stop an experiment early?

## Related topics
- [RAG Evaluation](../03-rag/rag-evaluation.md)
- [Experiment Tracking](./experiment-tracking.md)
- [Fallback Strategies](../07-scalability-and-reliability/fallback-strategies.md)

## TODO / Deep dive
- Experiment design for subjective outputs.
- Sequential testing concerns.
- Safe rollout checklists.
