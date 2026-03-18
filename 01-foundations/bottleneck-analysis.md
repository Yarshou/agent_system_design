# Bottleneck Analysis

## What it is
A method for finding the component that limits end-to-end performance, throughput, cost efficiency, or reliability.

## Why it matters
Optimization is expensive when it targets the wrong layer. In AI systems, the bottleneck may sit in retrieval, network hops, token generation, queueing, or downstream tools.

## How it works
Measure the full request path. Break the flow into stages such as preprocessing, retrieval, reranking, model prefill, decode, post-processing, and storage. Compare resource utilization and latency contribution across stages. Improve the dominant constraint first, then re-measure.

## Key components / parameters
- Critical path stages.
- Stage-level latency.
- CPU, GPU, memory, and network utilization.
- Queue depth and retry rate.
- Cost per stage.

## Trade-offs
- Deep instrumentation improves diagnosis but adds overhead.
- Local optimizations can shift the bottleneck elsewhere.

## Where it is used in system design
During capacity planning, incident debugging, performance tuning, and cost reduction work.

## Common mistakes
- Optimizing average latency instead of tail latency.
- Ignoring queueing and contention.
- Assuming the model is always the bottleneck.

## Metrics / how to evaluate
- P95 and P99 stage latency.
- Utilization saturation.
- Throughput before and after changes.

## Interview questions
- How would you find the bottleneck in a slow RAG pipeline?
- Why does tail latency matter more than average latency?
- What signs suggest batching is the bottleneck rather than the model?

## Related topics
- [Prefill vs Decode](../02-llm-systems/prefill-vs-decode.md)
- [Tracing](../08-observability/tracing.md)
- [Queues and Backpressure](../07-scalability-and-reliability/queues-and-backpressure.md)

## TODO / Deep dive
- Bottleneck examples by system type.
- Capacity modeling basics.
- Queueing theory shortcuts for interviews.
