# Drift Detection

## What it is
Drift detection monitors whether inputs, outputs, or outcomes have changed enough that model quality or safety may degrade.

## Why it matters
AI systems interact with changing users, documents, and environments. A model that worked at launch may quietly fail later.

## How it works
The system tracks changes in data distribution, embedding space, user behavior, and outcome metrics over time. Alerts are triggered when shifts exceed thresholds or when business results deteriorate. Drift analysis should lead to action such as retraining, prompt updates, index refresh, or rollback.

## Key components / parameters
- Baseline definition.
- Input and output signals.
- Thresholds.
- Detection cadence.
- Response workflow.

## Trade-offs
- Sensitive thresholds catch issues early but create noise.
- Stable thresholds reduce alerts but miss slow failure.
- Drift signals are useful only if linked to response plans.

## Where it is used in system design
In recommendation systems, RAG corpora, production classifiers, and evolving user-facing assistants.

## Common mistakes
- Monitoring only input drift.
- Using statistical drift without product metrics.
- Alerting without ownership.

## Metrics / how to evaluate
- Drift alert precision.
- Time to detection.
- Post-alert recovery time.
- Business impact correlation.

## Interview questions
- What kinds of drift matter in AI systems?
- Why is drift not only a training-data issue?
- How should teams respond to detected drift?

## Related topics
- [Cost Monitoring](../08-observability/cost-monitoring.md)
- [Alerting](../08-observability/alerting.md)
- [Synthetic Data](../05-fine-tuning/synthetic-data.md)

## TODO / Deep dive
- Drift metrics for embeddings and prompts.
- Baseline selection methods.
- Automated remediation strategies.
