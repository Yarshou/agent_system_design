# RLHF and DPO

## What it is
RLHF and DPO are methods for aligning model outputs with human or preference data rather than only next-token prediction.

## Why it matters
Many production goals involve tone, helpfulness, refusal behavior, and ranking preferences that are not captured well by standard supervised fine-tuning alone.

## How it works
RLHF typically uses a reward model and optimization loop to favor preferred outputs. DPO directly optimizes the model to prefer chosen outputs over rejected ones, often with less training complexity. Both rely on carefully constructed preference pairs or feedback signals.

## Key components / parameters
- Preference data quality.
- Reward or preference objective.
- Safety criteria.
- Base model behavior.
- Evaluation rubric.

## Trade-offs
- Preference tuning improves behavior but is data-hungry.
- RLHF can be powerful but operationally complex.
- DPO is simpler but still depends heavily on data quality.

## Where it is used in system design
For assistant alignment, tone control, refusal quality, and product-specific ranking preferences.

## Common mistakes
- Treating preference data as automatically high quality.
- Ignoring distribution shift after tuning.
- Evaluating only with automated metrics.

## Metrics / how to evaluate
- Human preference win rate.
- Safety violation rate.
- Helpfulness and harmlessness scores.
- Regression on base capabilities.

## Interview questions
- Why use preference optimization instead of supervised fine-tuning alone?
- How does DPO differ conceptually from RLHF?
- What is the main operational risk in preference tuning?

## Related topics
- [Synthetic Data](./synthetic-data.md)
- [A/B Testing](../06-mlops/ab-testing.md)
- [Guardrails](../09-security-and-governance/guardrails.md)

## TODO / Deep dive
- Preference data collection design.
- Offline versus online alignment evaluation.
- Alignment regressions and mitigation.
