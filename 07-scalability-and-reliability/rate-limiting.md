# Rate Limiting

## What it is
Rate limiting controls how frequently clients can send requests or consume expensive resources.

## Why it matters
AI systems can be abused easily because each request may trigger costly inference, retrieval, or tool execution.

## How it works
The system applies quotas based on user, API key, tenant, endpoint, or token usage. Limits may use fixed windows, sliding windows, token buckets, or concurrency caps. Well-designed limits also support premium tiers and backoff responses.

## Key components / parameters
- Limit scope.
- Time window.
- Burst allowance.
- Concurrency cap.
- Tier-based exceptions.

## Trade-offs
- Tight limits protect cost and stability but can hurt user experience.
- Loose limits improve usability but increase abuse risk.
- Token-based limits are fairer for LLMs than request-count limits alone.

## Where it is used in system design
In public APIs, enterprise platforms, multi-tenant assistants, and agent systems with tool calls.

## Common mistakes
- Limiting only requests, not tokens or tool usage.
- Returning vague errors without retry guidance.
- Forgetting internal service protections.

## Metrics / how to evaluate
- Rate-limit hit rate.
- Abuse incident rate.
- Cost protection effectiveness.
- False-positive block rate.

## Interview questions
- Why are token-based limits useful for LLM APIs?
- How do you rate-limit multi-tenant systems fairly?
- What is the difference between rate limiting and backpressure?

## Related topics
- [Queues and Backpressure](./queues-and-backpressure.md)
- [Cost Monitoring](../08-observability/cost-monitoring.md)
- [AI Governance](../09-security-and-governance/ai-governance.md)

## TODO / Deep dive
- Quota design by pricing model.
- Tiered throttling strategies.
- Retry and client guidance patterns.
