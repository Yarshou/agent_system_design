# LLM Systems

This section explains the mechanics of serving large language models in production. The goal is not model training theory; it is understanding the inference path, latency drivers, and architectural decisions that affect user experience and cost.

## Core themes
- Prefill and decode have different performance profiles.
- KV cache and batching are central serving optimizations.
- Context size, decoding strategy, and framework choice affect quality and throughput.
- Prompt design is an architectural concern when it changes reliability or latency.

## Start here
- [generation-models-and-decoding.md](./generation-models-and-decoding.md)
- [prefill-vs-decode.md](./prefill-vs-decode.md)
- [kv-cache.md](./kv-cache.md)

Related areas: [03-rag](../03-rag/README.md) and [07-scalability-and-reliability](../07-scalability-and-reliability/README.md).
