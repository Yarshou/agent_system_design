# Batching Strategies

## What it is
Batching combines multiple inference requests so hardware runs more efficiently. In LLM systems this can be static, dynamic, continuous, or stage-aware.

## Why it matters
Inference is expensive. Good batching improves throughput and cost efficiency, but poor batching can hurt latency and fairness.

## How it works
Requests are grouped by a scheduler based on arrival time, token counts, or phase of execution. Dynamic batching waits briefly to collect work. Continuous batching admits new requests while others are decoding. Effective policies try to keep devices busy without making short requests wait too long behind long ones.

## Key components / parameters
- Batch size limits.
- Wait window.
- Token-based packing.
- Priority classes.
- Scheduler fairness policy.

## Trade-offs
- Larger batches improve throughput but raise tail latency.
- Aggressive packing can starve urgent traffic.
- Continuous batching is efficient but harder to reason about.

## Where it is used in system design
In shared inference clusters, multi-tenant APIs, and bursty traffic workloads.

## Common mistakes
- Optimizing only average throughput.
- Mixing incompatible request sizes blindly.
- Forgetting premium or low-latency tiers.

## Metrics / how to evaluate
- Throughput.
- P95 latency.
- Queue wait time.
- GPU utilization.

## Interview questions
- When does dynamic batching help most?
- How do you avoid tail-latency blowups from batching?
- Why is continuous batching common in LLM serving?

## Related topics
- [Prefill vs Decode](./prefill-vs-decode.md)
- [Serving Frameworks](./serving-frameworks.md)
- [Queues and Backpressure](../07-scalability-and-reliability/queues-and-backpressure.md)

## TODO / Deep dive
- Scheduler design examples.
- Batching by tokens instead of requests.
- Multi-tenant fairness controls.
