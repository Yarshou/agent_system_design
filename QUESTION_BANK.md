# Банк вопросов

## Foundations
- Как ты уточняешь неоднозначные product requirements на интервью по AI system design?
- Какие нефункциональные требования важнее для internal copilot по сравнению с customer-facing assistant?
- Как бы ты нашёл bottleneck в медленном inference pipeline?

## LLM Systems
- Почему prefill и decode обычно оптимизируют по-разному?
- Какую проблему решает KV cache и какой ценой?
- Когда имеет смысл использовать dynamic batching?

## RAG and Search
- Как стратегия chunking и выбор embeddings влияют на качество ответа?
- В чём разница между retrieval и reranking?
- В каких случаях критична фильтрация по метаданным?

## Fine-Tuning
- Когда fine-tuning лучше подходит, чем RAG?
- В чём практическая польза LoRA и QLoRA?
- Как бы ты оценивал модель после preference tuning перед rollout?

## Production Systems
- Как проектировать систему под bursty traffic без избыточного provisioned capacity?
- Что нужно мониторить в LLM-продукте кроме latency и uptime?
- Как бы ты спроектировал fallback behavior, если основная модель недоступна?

## Security and Governance
- Чем prompt injection отличается от классических ошибок input validation?
- Какие controls снижают риск data leakage в AI-системах?
- Что AI governance добавляет поверх security?

## Practice advice
- Отвечай слоями: requirements, high-level design, detailed components, trade-offs, failure modes и metrics.
- Используй файлы из [interview](./interview/README.md), чтобы превращать эти вопросы в структурированные ответы.
