# KV Cache

## What it is
KV cache stores attention keys and values from prior tokens so the model does not recompute them on every decode step.

## Why it matters
Without KV cache, generation cost would rise sharply with output length. It is one of the main reasons modern LLM serving is practical at interactive latency.

## How it works
After the input is processed, the model keeps intermediate attention state for each layer and token. During decode, only the new token needs fresh computation while earlier context is reused from cache. This reduces repeated work but increases memory usage, especially for large batches and long contexts.

## Key components / parameters
- Cache size per request.
- Model layers and hidden dimensions.
- Context length.
- Eviction or reuse policy.
- Memory fragmentation behavior.

## Trade-offs
- Large caches reduce compute but consume GPU memory.
- More concurrent sessions can lower cache hit practicality.
- Long contexts may force smaller batches.

## Where it is used in system design
In interactive chat systems, long-running sessions, streaming generation, and multi-turn assistants.

## Common mistakes
- Treating cache memory as free.
- Forgetting session isolation.
- Ignoring cache invalidation when prompts change materially.

## Metrics / how to evaluate
- GPU memory per active session.
- Tokens per second.
- Time to next token.
- Cache eviction frequency.

## Interview questions
- What problem does KV cache solve?
- Why does KV cache create a memory bottleneck?
- How does long-session chat stress cache design?

## Related topics
- [Prefill vs Decode](./prefill-vs-decode.md)
- [Batching Strategies](./batching-strategies.md)
- [Autoscaling](../07-scalability-and-reliability/autoscaling.md)

## TODO / Deep dive
- Memory formulas and rough sizing.
- Paged attention and related techniques.
- Multi-turn session management patterns.
