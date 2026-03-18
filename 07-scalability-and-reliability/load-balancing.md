# Load Balancing

## What it is
Load balancing distributes incoming traffic across compute resources so no single instance becomes overloaded.

## Why it matters
AI inference workloads are expensive and uneven. Good balancing improves latency, availability, and hardware utilization.

## How it works
A balancer routes requests across regions, clusters, or workers using policies such as round robin, least connections, weighted routing, or latency-aware routing. In AI systems, routing may also consider model availability, GPU type, tenant priority, or prompt size.

## Key components / parameters
- Routing policy.
- Health checks.
- Session affinity needs.
- Regional failover.
- Capacity weights.

## Trade-offs
- Smart routing improves efficiency but adds control-plane complexity.
- Session affinity simplifies context reuse but can create hotspots.
- Cross-region balancing improves resilience but adds latency.

## Where it is used in system design
At API gateways, inference clusters, vector search fleets, and tool-calling backends.

## Common mistakes
- Ignoring warm-up time for model workers.
- Overusing sticky sessions.
- Not separating traffic by priority or model class.

## Metrics / how to evaluate
- Worker utilization balance.
- Request success rate.
- P95 latency.
- Failover recovery time.

## Interview questions
- What extra factors matter in AI load balancing?
- When do sticky sessions help or hurt?
- How do you route across different model tiers?

## Related topics
- [Autoscaling](./autoscaling.md)
- [Fallback Strategies](./fallback-strategies.md)
- [Serving Frameworks](../02-llm-systems/serving-frameworks.md)

## TODO / Deep dive
- GPU-aware routing.
- Multi-region inference patterns.
- Priority-aware balancing.
