# Experiment Tracking

## What it is
Experiment tracking records model, prompt, dataset, configuration, and metric changes so teams can compare runs and reproduce results.

## Why it matters
AI progress is hard to trust when improvements cannot be reproduced or explained.

## How it works
Each run stores metadata such as code version, data snapshot, hyperparameters, prompt version, evaluation results, and artifacts. Teams compare experiments over time, identify regressions, and decide which version should move forward.

## Key components / parameters
- Run metadata.
- Artifact references.
- Evaluation results.
- Prompt or model version.
- Ownership and notes.

## Trade-offs
- Rich tracking improves learning but adds workflow overhead.
- Minimal tracking moves faster but weakens reproducibility.
- Too many metrics can obscure the key result.

## Where it is used in system design
In prompt iteration, retriever tuning, fine-tuning experiments, and online rollout analysis.

## Common mistakes
- Logging metrics without linking data and code.
- Comparing runs with different evaluation sets.
- Not capturing prompt versions.

## Metrics / how to evaluate
- Reproducibility rate.
- Time to identify the best run.
- Regression detection speed.
- Traceability of released assets.

## Interview questions
- What should be tracked for prompt experiments?
- Why is dataset versioning part of experiment tracking?
- How do you compare runs fairly?

## Related topics
- [ML Pipelines](./ml-pipelines.md)
- [Prompt Engineering in Architecture](../02-llm-systems/prompt-engineering-in-architecture.md)
- [A/B Testing](./ab-testing.md)

## TODO / Deep dive
- Tracking schema design.
- Run comparison dashboards.
- Governance requirements for experiment metadata.
