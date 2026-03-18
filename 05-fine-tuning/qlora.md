# QLoRA

## What it is
QLoRA combines low-rank adaptation with quantized base model weights so large models can be fine-tuned on smaller hardware.

## Why it matters
It lowers the hardware barrier for experimentation and domain adaptation while keeping most of the efficiency benefits of LoRA.

## How it works
The base model is stored in a low-precision format, reducing memory use. LoRA adapters are trained on top of that quantized model, allowing gradient updates without full-precision fine-tuning of all weights. This makes large models more accessible for training.

## Key components / parameters
- Quantization format.
- Adapter rank.
- Hardware memory budget.
- Gradient checkpointing or memory controls.
- Dataset quality.

## Trade-offs
- QLoRA enables cheaper training but can be more complex to debug.
- Quantization may reduce headroom for certain tasks.
- Training convenience does not guarantee deployment simplicity.

## Where it is used in system design
In resource-constrained fine-tuning pipelines and rapid domain adaptation experiments.

## Common mistakes
- Assuming QLoRA quality is always equal to LoRA.
- Ignoring deployment differences from training setup.
- Using it with weak data and expecting large gains.

## Metrics / how to evaluate
- Task performance.
- GPU memory used during training.
- Training speed.
- Adapter portability.

## Interview questions
- What extra problem does QLoRA solve compared with LoRA?
- Why is quantization useful during fine-tuning?
- What risks does QLoRA introduce?

## Related topics
- [LoRA](./lora.md)
- [Quantization](../04-vector-databases/quantization.md)
- [ML Pipelines](../06-mlops/ml-pipelines.md)

## TODO / Deep dive
- Quantization choices in practice.
- Training memory optimization patterns.
- Deployment constraints after QLoRA training.
