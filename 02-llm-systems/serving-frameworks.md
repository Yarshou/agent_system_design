# Serving Frameworks

## What it is
Serving frameworks are the runtime systems that load models, schedule requests, manage memory, and expose inference APIs.

## Why it matters
Framework choice affects performance, hardware efficiency, deployment complexity, and which optimizations are available out of the box.

## How it works
A serving framework wraps model execution with request routing, batching, memory management, streaming, and observability hooks. Some frameworks optimize for high-throughput GPU inference, while others prioritize portability or support for multiple model families.

## Key components / parameters
- Model loading and sharding support.
- Batching and scheduling features.
- Memory management.
- Streaming support.
- Multi-model or multi-tenant capabilities.

## Trade-offs
- Specialized frameworks can be faster but less flexible.
- Simple runtimes are easier to operate but may leave performance on the table.
- Vendor lock-in can reduce long-term portability.

## Where it is used in system design
At the inference layer behind internal services, public APIs, and agent platforms.

## Common mistakes
- Selecting a framework only by benchmark headlines.
- Ignoring operability and debugging support.
- Underestimating migration cost later.

## Metrics / how to evaluate
- Tokens per second.
- Time to first token.
- Operational stability.
- Ease of deployment and rollback.

## Interview questions
- What features matter when choosing an LLM serving framework?
- Why is the fastest benchmark not always the best production choice?
- How does serving framework choice interact with batching?

## Related topics
- [Batching Strategies](./batching-strategies.md)
- [KV Cache](./kv-cache.md)
- [Model Registry](../06-mlops/model-registry.md)

## TODO / Deep dive
- Framework comparison matrix.
- GPU memory management patterns.
- Rollout strategies for model-serving stacks.
