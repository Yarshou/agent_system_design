# Prefill vs Decode

## What it is
Prefill is the stage where the model processes the full input context. Decode is the iterative stage where it generates one token at a time.

## Why it matters
These two phases behave differently on hardware and create different optimization opportunities. Confusing them leads to poor serving decisions.

## How it works
During prefill, compute is parallel across input tokens, so throughput is often high but memory pressure can spike. During decode, each step depends on the previous token, so the process is sequential and latency-sensitive. Optimizations such as batching, KV cache reuse, and scheduling must account for this difference.

## Key components / parameters
- Input length.
- Output length.
- GPU memory.
- Batch size.
- KV cache reuse.

## Trade-offs
- Long prompts hurt prefill cost.
- Long outputs hurt decode latency.
- Batching helps prefill more easily than decode.

## Where it is used in system design
In inference scheduling, cost modeling, prompt-size control, and hardware capacity planning.

## Common mistakes
- Measuring only total latency.
- Ignoring prompt growth over time.
- Assuming decode can parallelize like prefill.

## Metrics / how to evaluate
- Time to first token.
- Tokens per second.
- GPU memory utilization.
- Prompt versus generation token ratio.

## Interview questions
- Why is time to first token tied closely to prefill?
- What system changes improve decode performance?
- How do long contexts affect serving economics?

## Related topics
- [KV Cache](./kv-cache.md)
- [Batching Strategies](./batching-strategies.md)
- [Context Window Management](./context-window-management.md)

## TODO / Deep dive
- Hardware implications of each stage.
- Scheduling policies for mixed workloads.
- Capacity planning examples.
