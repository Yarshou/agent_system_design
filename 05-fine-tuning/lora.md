# LoRA

## What it is
LoRA, or Low-Rank Adaptation, is a parameter-efficient fine-tuning method that updates a small set of learned matrices instead of all model weights.

## Why it matters
It makes fine-tuning cheaper, faster, and easier to store than full-model training.

## How it works
Instead of modifying every weight, LoRA inserts low-rank trainable adapters into selected layers. The base model remains frozen while only the adapter parameters are updated. At inference time, the adapters are merged or applied alongside the base model.

## Key components / parameters
- Rank size.
- Target modules.
- Training dataset quality.
- Learning rate.
- Adapter storage strategy.

## Trade-offs
- LoRA is efficient but may underperform full fine-tuning for some tasks.
- Very low rank saves cost but can limit adaptation power.
- Adapter management adds operational overhead.

## Where it is used in system design
For domain adaptation, style control, instruction following, and multi-tenant model customization.

## Common mistakes
- Believing LoRA removes the need for evaluation.
- Choosing rank without validation.
- Ignoring inference-time adapter management.

## Metrics / how to evaluate
- Task-specific accuracy or win rate.
- Training cost.
- Adapter size.
- Inference overhead.

## Interview questions
- Why is LoRA cheaper than full fine-tuning?
- What does the rank parameter affect?
- When is LoRA a good production choice?

## Related topics
- [QLoRA](./qlora.md)
- [Synthetic Data](./synthetic-data.md)
- [Model Registry](../06-mlops/model-registry.md)

## TODO / Deep dive
- Adapter composition patterns.
- Layer selection heuristics.
- Multi-adapter serving strategies.
