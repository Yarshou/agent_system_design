# Agentic System

## What it is
An agentic system is a pattern where a model plans, selects tools, observes results, and iterates toward a goal rather than producing one direct response.

## Why it matters
Some tasks require decomposition, external actions, and multi-step reasoning that a single prompt cannot reliably solve.

## How it works
The system provides the model with goals, tool interfaces, policies, and memory. The agent chooses actions, calls tools, reads outputs, and may loop until it reaches a completion condition or a limit. Guardrails, monitoring, and sandboxing become critical because the model now influences actions, not only text.

## Key components / parameters
- Planner or controller.
- Tool registry.
- Execution limits.
- Memory or state store.
- Safety and approval checks.

## Trade-offs
- Agents increase capability but expand failure modes.
- More autonomy reduces manual orchestration but raises unpredictability.
- Tool-rich systems need stronger observability and security.

## Where it is used in system design
In workflow automation, research assistants, coding agents, and multi-step support operations.

## Common mistakes
- Giving broad tool access too early.
- No budget or loop limits.
- Weak tracing of intermediate steps.

## Metrics / how to evaluate
- Task completion rate.
- Tool-call success rate.
- Step count per task.
- Unsafe action rate.

## Interview questions
- What makes agentic systems harder to operate than chatbots?
- How do you constrain agent behavior safely?
- When is an agent overkill?

## Related topics
- [Prompt Injection](../09-security-and-governance/prompt-injection.md)
- [Tracing](../08-observability/tracing.md)
- [Guardrails](../09-security-and-governance/guardrails.md)

## TODO / Deep dive
- Planner-controller patterns.
- Tool approval workflows.
- Agent evaluation methodologies.
