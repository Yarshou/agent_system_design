# Autoscaling

## What it is
Autoscaling adjusts system capacity based on demand or resource signals.

## Why it matters
AI workloads are expensive and bursty. Static provisioning wastes money or fails under spikes.

## How it works
Policies observe metrics such as queue depth, request rate, GPU utilization, or latency and then add or remove workers. Effective autoscaling also accounts for warm-up time, model loading cost, and the difference between short bursts and sustained demand.

## Key components / parameters
- Scaling signal.
- Scale-out and scale-in thresholds.
- Cooldown policy.
- Warm-up time.
- Minimum safe capacity.

## Trade-offs
- Aggressive scaling improves responsiveness but can flap.
- Conservative scaling is stable but may miss spikes.
- More spare capacity improves latency but raises cost.

## Where it is used in system design
In inference fleets, retrieval clusters, and background processing systems.

## Common mistakes
- Scaling only on CPU for GPU-heavy workloads.
- Ignoring model load time.
- Scaling down too quickly.

## Metrics / how to evaluate
- Capacity response time.
- Utilization efficiency.
- Queue growth during spikes.
- Cost versus idle capacity.

## Interview questions
- What signals should drive autoscaling for LLM serving?
- Why is warm-up time important?
- How do you avoid oscillation?

## Related topics
- [Load Balancing](./load-balancing.md)
- [KV Cache](../02-llm-systems/kv-cache.md)
- [Queues and Backpressure](./queues-and-backpressure.md)

## TODO / Deep dive
- Predictive versus reactive scaling.
- Pre-warming strategies.
- Scaling policies by traffic class.
