# Deep Dive Checklist

## What it is
A checklist of areas to explore when the interviewer asks for more detail on one part of the system.

## Why it matters
Many interviews shift from architecture sketch to detailed reasoning. A checklist helps keep the deep dive rigorous.

## How it works
Pick the most important subsystem and examine data flow, storage, scaling, latency, failure modes, security, observability, and metrics. Tie the details back to the original requirements so the deep dive remains relevant.

## Key components / parameters
- Data path.
- Capacity assumptions.
- Failure handling.
- Security and privacy.
- Monitoring and evaluation.

## Trade-offs
- Deep detail shows rigor but can lose breadth.
- Broad answers sound polished but may feel shallow.

## Where it is used in system design
In interviews, design reviews, and architecture documentation.

## Common mistakes
- Deep diving into a low-risk component.
- Discussing internals without user impact.
- Forgetting failure modes and metrics.

## Metrics / how to evaluate
- Depth of reasoning.
- Relevance to requirements.
- Coverage of risks and trade-offs.

## Interview questions
- Which subsystem should you choose for a deep dive?
- What topics should always be covered in a deep dive?
- How do you recover if you chose the wrong component?

## Related topics
- [Bottleneck Analysis](../01-foundations/bottleneck-analysis.md)
- [Answer Structure](./answer-structure.md)
- [Question Bank](../QUESTION_BANK.md)

## TODO / Deep dive
- Deep-dive templates by subsystem type.
- Failure-mode examples.
- Sample follow-up questions.
