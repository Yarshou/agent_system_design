# Requirements Clarification

## What it is
The process of converting a vague AI product request into explicit goals, users, constraints, and success criteria.

## Why it matters
Many poor designs come from solving the wrong problem. Clarification prevents overengineering and helps justify trade-offs later.

## How it works
Start by identifying the user, the core task, and the expected output quality. Then separate must-have functionality from nice-to-have features. Clarify traffic assumptions, data sources, latency expectations, and risk tolerance before selecting models or infrastructure.

## Key components / parameters
- Primary user and use case.
- Input and output format.
- Volume, concurrency, and growth assumptions.
- Acceptable latency, cost, and error rate.
- Data freshness and compliance constraints.

## Trade-offs
- Fast assumptions speed discussion but increase risk.
- Detailed clarification improves design quality but consumes interview time.

## Where it is used in system design
At the beginning of every interview answer and every real architecture proposal.

## Common mistakes
- Jumping to a model choice too early.
- Ignoring edge cases and user segments.
- Treating quality as subjective without defining it.

## Metrics / how to evaluate
- Number of critical unknowns resolved.
- Alignment between proposed design and stated constraints.

## Interview questions
- Which requirement would you clarify first for an enterprise copilot?
- How do you turn “high quality” into measurable goals?
- What assumptions are safe to make if the interviewer is silent?

## Related topics
- [Non-Functional Requirements](./non-functional-requirements.md)
- [System Design Answer Framework](./system-design-answer-framework.md)
- [Question Bank](../QUESTION_BANK.md)

## TODO / Deep dive
- Clarification checklists by product type.
- Examples of good versus bad assumptions.
- Mapping requirements to architecture decisions.
