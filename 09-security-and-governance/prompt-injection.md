# Prompt Injection

## What it is
Prompt injection is an attack where untrusted input tries to override system instructions or manipulate model behavior.

## Why it matters
LLM systems often treat text as both data and instructions. That makes them vulnerable in ways classic software is not.

## How it works
Malicious or accidental instructions can arrive from user input, retrieved documents, web pages, or tool outputs. If the model cannot reliably distinguish trusted policy from untrusted content, it may reveal hidden data, ignore safety rules, or take unintended actions.

## Key components / parameters
- Trusted versus untrusted context.
- Instruction hierarchy.
- Tool access scope.
- Retrieval source trust.
- Output validation.

## Trade-offs
- Strong defenses reduce risk but can limit flexibility.
- Rich tool use increases value but expands attack surface.
- Full content isolation is ideal but often hard in practice.

## Where it is used in system design
In RAG assistants, browser agents, code agents, and tool-using enterprise copilots.

## Common mistakes
- Assuming the model will always follow the system prompt.
- Mixing retrieved text with instructions carelessly.
- Granting tools excessive permissions.

## Metrics / how to evaluate
- Injection success rate.
- Unsafe action rate.
- Sensitive-data exposure rate.
- Guardrail bypass frequency.

## Interview questions
- Why is prompt injection different from normal bad input?
- What are the main defenses against indirect prompt injection?
- How do tool permissions affect risk?

## Related topics
- [Guardrails](./guardrails.md)
- [Data Leakage](./data-leakage.md)
- [Agentic System](../10-design-patterns/agentic-system.md)

## TODO / Deep dive
- Defense-in-depth patterns.
- Red-team test cases.
- Secure prompt assembly patterns.
