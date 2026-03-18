# Queues and Backpressure

## What it is
Queues buffer work when demand exceeds immediate capacity, and backpressure slows or rejects producers to prevent overload.

## Why it matters
Without these controls, AI systems can collapse under bursty traffic or downstream slowness.

## How it works
Requests are placed into a queue when they cannot be processed immediately. Consumers drain work at sustainable rates. Backpressure signals upstream services or clients to retry, slow down, or degrade functionality. Queue priority and deadline handling are critical for interactive AI applications.

## Key components / parameters
- Queue type and durability.
- Priority policy.
- Max queue depth.
- Retry behavior.
- Backpressure signal.

## Trade-offs
- Queues improve stability but add latency.
- Strong backpressure protects the system but may reject users.
- Durable queues improve reliability but cost more.

## Where it is used in system design
In asynchronous generation, embedding jobs, indexing pipelines, and burst-control layers before inference.

## Common mistakes
- Using queues without deadlines.
- Retrying blindly and making overload worse.
- Mixing interactive and batch traffic in one queue.

## Metrics / how to evaluate
- Queue depth.
- Queue wait time.
- Drop or rejection rate.
- Consumer lag.

## Interview questions
- When should a request be queued versus rejected?
- Why can retries worsen overload?
- How do you separate batch from latency-sensitive traffic?

## Related topics
- [Rate Limiting](./rate-limiting.md)
- [Batching Strategies](../02-llm-systems/batching-strategies.md)
- [Bottleneck Analysis](../01-foundations/bottleneck-analysis.md)

## TODO / Deep dive
- Deadline-aware queueing.
- Priority inversion risks.
- Backpressure in streaming systems.
