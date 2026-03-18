# Tradeoffs

| Decision Area | Option A | Option B | Main Trade-off |
| --- | --- | --- | --- |
| Knowledge updates | Prompt only | RAG | Simplicity vs freshness |
| Model adaptation | RAG | Fine-tuning | External knowledge vs behavior change |
| Search quality | Exact search | ANN | Accuracy vs latency/cost |
| Vector indexing | HNSW | IVF | Read latency vs memory/build cost |
| Compression | Full precision | Quantization | Quality margin vs memory savings |
| Traffic handling | Real-time only | Queue-assisted | Low delay vs stability under bursts |
| Reliability | Single model | Fallback cascade | Simplicity vs resilience |
| Evaluation | Offline only | Offline + online | Speed of iteration vs realism |
| Serving | Static capacity | Autoscaling | Predictability vs efficiency |
| Safety | Light filtering | Multi-layer guardrails | User freedom vs control |
| Observability | Basic metrics | Full traces + metrics | Lower overhead vs stronger diagnosis |
| Training data | Human-labeled | Synthetic-augmented | Quality control vs scale |

## How to use this table
- Start from the user requirement, not the technology preference.
- Evaluate cost, latency, quality, and operational complexity together.
- Revisit trade-offs after traffic and failure patterns become clear.

See also [01-foundations/non-functional-requirements.md](./01-foundations/non-functional-requirements.md) and [05-fine-tuning/prompt-vs-rag-vs-finetuning.md](./05-fine-tuning/prompt-vs-rag-vs-finetuning.md).
