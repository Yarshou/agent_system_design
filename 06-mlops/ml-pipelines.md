# ML Pipelines

## What it is
ML pipelines are repeatable workflows for data preparation, training, evaluation, packaging, and deployment.

## Why it matters
Without pipelines, AI systems become hard to reproduce, compare, and operate safely over time.

## How it works
A pipeline breaks work into stages with explicit inputs, outputs, and dependencies. Artifacts such as datasets, model versions, metrics, and configurations are tracked so runs can be repeated and audited. Production pipelines often include approval gates before deployment.

## Key components / parameters
- Data ingestion.
- Training and evaluation steps.
- Artifact storage.
- Versioned configuration.
- Approval and rollback stages.

## Trade-offs
- More automation improves repeatability but raises setup cost.
- Highly generic pipelines can become hard to reason about.
- Fast iteration sometimes conflicts with strict controls.

## Where it is used in system design
Across model training, prompt evaluation, embedding refresh, and deployment workflows.

## Common mistakes
- Hiding important logic in ad hoc scripts.
- Not versioning datasets.
- Skipping rollback planning.

## Metrics / how to evaluate
- Run reproducibility.
- Pipeline failure rate.
- Time from experiment to deployment.
- Audit completeness.

## Interview questions
- Why are pipelines important in AI systems?
- What should be versioned in an ML pipeline?
- How do you keep pipelines flexible but controlled?

## Related topics
- [Experiment Tracking](./experiment-tracking.md)
- [Model Registry](./model-registry.md)
- [Drift Detection](./drift-detection.md)

## TODO / Deep dive
- Pipeline patterns by team size.
- Approval gates for foundation model changes.
- Data lineage implementation options.
