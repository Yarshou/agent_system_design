# AI System Design

Структурированная база знаний для обучения, подготовки к интервью и практического проектирования систем с современными AI-приложениями. Репозиторий сфокусирован на решениях, которые возникают между возможностями модели и реальностью production: задержка (latency), качество retrieval, надёжность, наблюдаемость (observability), governance и стоимость.

## Что покрывает этот репозиторий
- Базовые принципы формулирования требований к AI-системам.
- Концепции serving для больших языковых моделей (Large Language Models, LLMs): decoding, KV cache, batching и управление контекстом.
- Retrieval-augmented generation (RAG), векторный поиск и настройка релевантности.
- Стратегии fine-tuning и случаи, когда его не стоит использовать.
- MLOps, масштабируемость, наблюдаемость и governance.
- Переиспользуемые структуры ответов для интервью и шаблоны тем.

## Как использовать репозиторий
- Начните с [LEARNING_PATH.md](./LEARNING_PATH.md), чтобы пройти материал в правильной последовательности.
- Используйте [INDEX.md](./INDEX.md) как основную точку навигации.
- Обращайтесь к [GLOSSARY.md](./GLOSSARY.md), когда термины начинают перегружаться смыслом.
- Используйте [QUESTION_BANK.md](./QUESTION_BANK.md) для повторения и mock interviews.

## Принципы организации
- Короткие и консистентные файлы по темам.
- Фокус на интервью, но с учётом production-реалий.
- Плотная связность между смежными концепциями.
- Возможность безболезненно расширять темы в глубокие разборы.

## Карта репозитория
- [01-foundations](./01-foundations/README.md)
- [02-llm-systems](./02-llm-systems/README.md)
- [03-rag](./03-rag/README.md)
- [04-vector-databases](./04-vector-databases/README.md)
- [05-fine-tuning](./05-fine-tuning/README.md)
- [06-mlops](./06-mlops/README.md)
- [07-scalability-and-reliability](./07-scalability-and-reliability/README.md)
- [08-observability](./08-observability/README.md)
- [09-security-and-governance](./09-security-and-governance/README.md)
- [10-design-patterns](./10-design-patterns/README.md)
- [interview](./interview/README.md)
- [templates](./templates/README.md)
