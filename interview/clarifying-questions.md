# Clarifying Questions

## What it is
A set of questions used to uncover scope, constraints, and hidden priorities before proposing a design.

## Why it matters
The fastest way to give a weak answer is to solve the wrong problem confidently.

## How it works
Ask questions about users, traffic, data, latency, quality expectations, security, and acceptable failure behavior. Use the answers to rank what matters most instead of treating every requirement equally.

## Key components / parameters
- User and use case.
- Input/output expectations.
- Scale assumptions.
- Safety and compliance needs.
- Cost and latency priorities.

## Trade-offs
- More questions reduce ambiguity but consume time.
- Too few questions can lock you into bad assumptions.

## Where it is used in system design
At the beginning of interviews and during architecture discovery sessions.

## Common mistakes
- Asking generic questions without using the answers.
- Avoiding uncomfortable constraint discussions.
- Clarifying features but not operational goals.

## Metrics / how to evaluate
- Number of critical unknowns resolved.
- Quality of resulting assumptions.
- Alignment between question set and final design.

## Interview questions
- Which questions are most valuable in the first two minutes?
- When should you stop clarifying and start designing?
- How do clarifying questions differ for consumer versus enterprise systems?

## Related topics
- [Requirements Clarification](../01-foundations/requirements-clarification.md)
- [Answer Structure](./answer-structure.md)
- [Deep Dive Checklist](./deep-dive-checklist.md)

## TODO / Deep dive
- Clarifying question banks by domain.
- Time-boxing techniques.
- Examples of question-driven pivots.
