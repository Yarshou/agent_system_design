# Chatbot with Memory

## What it is
A chatbot with memory is an assistant pattern that preserves useful user or conversation state across turns.

## Why it matters
Many real products need continuity. Without memory, the assistant repeatedly asks for context and feels unreliable.

## How it works
The system stores conversation history, user profile signals, task state, or summarized long-term memory. For each turn it decides what to retrieve, summarize, or discard before building the prompt. Good designs distinguish ephemeral context from durable user memory.

## Key components / parameters
- Session store.
- Memory retrieval policy.
- Summarization logic.
- Privacy and consent model.
- Prompt budget allocation.

## Trade-offs
- More memory improves continuity but raises privacy and cost concerns.
- Long histories help context but hurt latency.
- Durable memory increases product value but needs governance.

## Where it is used in system design
In personal assistants, support bots, tutoring systems, and workplace copilots.

## Common mistakes
- Storing everything forever.
- Mixing user facts with session noise.
- Not giving users visibility or control.

## Metrics / how to evaluate
- Follow-up task success rate.
- Repetition rate.
- Prompt token growth.
- Memory retrieval usefulness.

## Interview questions
- What kinds of memory should be stored?
- How do you manage long conversation history?
- What privacy controls are needed for memory?

## Related topics
- [Context Window Management](../02-llm-systems/context-window-management.md)
- [Data Leakage](../09-security-and-governance/data-leakage.md)
- [RAG Overview](../03-rag/rag-overview.md)

## TODO / Deep dive
- Memory schemas.
- User-controlled memory features.
- Long-term versus short-term memory design.
