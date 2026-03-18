# Synthetic Data

## What it is
Synthetic data is training or evaluation data generated programmatically or by models rather than collected directly from humans or production sources.

## Why it matters
It can scale data generation, cover rare cases, and reduce labeling cost, but it can also amplify errors and bias.

## How it works
A system defines target tasks, schemas, or edge cases, then uses templates, simulators, rules, or stronger models to generate examples. The generated data is filtered, sampled, and sometimes reviewed by humans before being used for training or testing.

## Key components / parameters
- Data generation strategy.
- Diversity controls.
- Filtering and deduplication.
- Human review policy.
- Provenance tracking.

## Trade-offs
- Synthetic data scales quickly but may lack realism.
- Strong filtering improves quality but reduces volume.
- Overuse can make models learn artifacts instead of tasks.

## Where it is used in system design
In fine-tuning, evaluation set expansion, safety testing, and rare-case simulation.

## Common mistakes
- Training on synthetic data without provenance tracking.
- Using one model to both generate and judge quality.
- Ignoring distribution mismatch with real users.

## Metrics / how to evaluate
- Coverage of target scenarios.
- Human acceptance rate.
- Downstream model improvement.
- Artifact or duplication rate.

## Interview questions
- When is synthetic data worth using?
- What are its biggest quality risks?
- How do you validate that it helps rather than hurts?

## Related topics
- [LoRA](./lora.md)
- [RAG Evaluation](../03-rag/rag-evaluation.md)
- [AI Governance](../09-security-and-governance/ai-governance.md)

## TODO / Deep dive
- Synthetic data pipelines.
- Human-in-the-loop validation.
- Distillation versus augmentation use cases.
