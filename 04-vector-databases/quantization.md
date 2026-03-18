# Quantization

## What it is
Quantization compresses vector or model representations into lower-precision formats to reduce memory and improve efficiency.

## Why it matters
Large embedding collections and large models are expensive to store and serve. Quantization can make otherwise impractical systems affordable.

## How it works
Instead of storing full-precision values, the system stores approximations using fewer bits. In vector search, product or scalar quantization compresses embeddings. In model serving, weight quantization reduces memory footprint and may enable larger models on smaller hardware.

## Key components / parameters
- Precision level.
- Compression scheme.
- Calibration or training method.
- Recall or quality tolerance.
- Hardware support.

## Trade-offs
- Lower precision saves memory but can reduce quality.
- Compression can improve cache behavior but complicates debugging.
- Some methods are hardware-friendly, others are not.

## Where it is used in system design
In vector databases, edge deployment, cost-sensitive inference, and large-scale retrieval systems.

## Common mistakes
- Quantizing without measuring task impact.
- Using one scheme across all workloads.
- Ignoring operational complexity.

## Metrics / how to evaluate
- Memory reduction.
- Recall or task quality drop.
- Query or inference latency.
- Cost savings.

## Interview questions
- Why is quantization attractive in vector systems?
- What is the main risk of aggressive quantization?
- How does quantization interact with ANN indexing?

## Related topics
- [HNSW](./hnsw.md)
- [IVF](./ivf.md)
- [QLoRA](../05-fine-tuning/qlora.md)

## TODO / Deep dive
- Product quantization basics.
- Weight versus activation quantization.
- Deployment validation methods.
