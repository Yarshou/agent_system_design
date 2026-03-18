# Cost Monitoring

## What it is
Cost monitoring tracks where money is spent across model inference, retrieval, storage, networking, and supporting infrastructure.

## Why it matters
AI systems can look healthy technically while failing economically. Cost visibility is necessary for sustainable operation.

## How it works
The system attributes cost to requests, features, tenants, and components. Common cost drivers include prompt size, output length, model tier, vector storage, and failed retries. Dashboards and alerts highlight when usage patterns or regressions change unit economics.

## Key components / parameters
- Cost attribution granularity.
- Token and model usage.
- Storage and index costs.
- Retry and fallback costs.
- Budget thresholds.

## Trade-offs
- Fine-grained attribution improves control but increases instrumentation effort.
- Coarse tracking is easier but hides waste.
- Cost optimizations can reduce quality if applied blindly.

## Where it is used in system design
In pricing, capacity planning, tenant management, and optimization reviews.

## Common mistakes
- Tracking total spend without unit metrics.
- Ignoring hidden costs from retries and long prompts.
- Optimizing for token cost while hurting task success.

## Metrics / how to evaluate
- Cost per request.
- Cost per successful task.
- Cost by tenant or feature.
- Spend anomaly rate.

## Interview questions
- What are the main cost drivers in a RAG system?
- Why is cost per successful task better than raw cost per request?
- How do you detect waste in prompt-heavy systems?

## Related topics
- [Rate Limiting](../07-scalability-and-reliability/rate-limiting.md)
- [Prompt Engineering in Architecture](../02-llm-systems/prompt-engineering-in-architecture.md)
- [Tradeoffs](../TRADEOFFS.md)

## TODO / Deep dive
- Cost attribution models.
- Budget guardrails.
- Cost-quality optimization workflows.
