# Фреймворк ответа на system design интервью (System Design Answer Framework)

## Что это
Фреймворк ответа на system design интервью (System Design Answer Framework) — это повторяемая структура, которая помогает перейти от неясной задачи к архитектуре, затем к trade-offs, failure modes и метрикам.

Цель фреймворка не в том, чтобы звучать шаблонно. Его задача — удерживать разговор структурированным под давлением времени и показывать зрелое инженерное мышление: управление scope, явные assumptions, причинно-следственную связь между требованиями и архитектурой.

## Зачем это нужно
На AI system design интервью многие кандидаты знают правильные строительные блоки, но отвечают в хаотичном порядке: сразу говорят про модель, потом про RAG, потом про scaling, потом вспоминают требования. Такой ответ трудно оценивать, потому что в нём не видно логики.

Хороший answer framework нужен, потому что он:

- заставляет начать с уточнения задачи;
- не даёт слишком рано уйти в implementation detail;
- делает trade-offs явными;
- создаёт естественные точки синхронизации с интервьюером;
- помогает не забыть AI-specific concerns: quality, grounding, safety, cost, observability.

## Как это работает
Практически удобен следующий flow.

1. Clarify the problem.
   Уточнить пользователя, use case, success criteria, ограничения и риск-профиль. Если данных не хватает, явно назвать assumptions.
2. Define scope and priorities.
   Сказать, какую минимальную версию системы ты проектируешь, что оставляешь вне scope, и какие NFRs будут главными.
3. Sketch high-level architecture.
   Описать крупные компоненты и основной request path: client, API layer, orchestration, retrieval/data layer, model serving, tools, storage, observability.
4. Walk the critical path.
   Провести один запрос через систему шаг за шагом. Именно здесь ответ перестаёт быть набором коробок.
5. Deep dive в самые рискованные зоны.
   Обычно это retrieval, model serving, agent orchestration, evaluation, multi-tenancy, safety или reliability.
6. Обсудить trade-offs и альтернативы.
   Нужно показать, что было оптимизировано намеренно, а что сознательно упрощено.
7. Покрыть failure modes и mitigations.
   Где система ломается, как это видно и как она деградирует без катастрофы.
8. Закрыть ответ метриками и эволюцией.
   Что измеряем, как валидируем дизайн и как система будет расти при ужесточении требований.

## Ключевые компоненты / параметры
- Clarifying questions и assumptions.
- Функциональный scope и non-goals.
- Приоритизированные NFRs.
- High-level diagram и request flow.
- Data flow и control flow.
- Capacity assumptions: traffic, concurrency, token volume, storage growth.
- Области deep dive: serving, retrieval, guardrails, tools, evaluation, reliability.
- Failure handling: retries, fallback, rate limits, degradation modes.
- Success metrics: latency, quality, cost, reliability, business metrics.

## Trade-offs
- Жёсткий шаблон улучшает ясность, но может звучать слишком механически.
- Если долго уточнять требования, не останется времени на архитектуру.
- Если остаться слишком высоко, ответ будет общим.
- Если слишком рано уйти в deep dive, можно потерять целостность системы.
- Попытка покрыть всё одинаково почти всегда слабее, чем фокус на самых рискованных решениях.

## Как выбирать
Глубину ответа нужно выбирать по типу задачи и уровню риска.

- Для knowledge assistant глубже идти в retrieval, grounding и evaluation.
- Для high-scale inference system глубже идти в serving, batching, caching и latency control.
- Для agentic system глубже идти в tool orchestration, permissions, rollback и failure isolation.
- Для regulated domain глубже идти в privacy, auditability, approval flow и compliance boundaries.

Полезная эвристика:

- Сначала сделать дизайн корректным относительно задачи.
- Потом сделать его надёжным.
- Потом сделать его эффективным по latency и cost.

## System design perspective
- Где это находится в архитектуре:
  В интервью, design review, architecture documents и technical proposals.
- С чем взаимодействует:
  С [requirements-clarification.md](./requirements-clarification.md), [non-functional-requirements.md](./non-functional-requirements.md), [bottleneck-analysis.md](./bottleneck-analysis.md), а также с [../interview/README.md](../interview/README.md).
- На какие решения влияет:
  На порядок изложения, уровень детализации, выбор deep dive и то, насколько убедительно видны причинно-следственные связи в дизайне.

## Failure modes
- Что ломается:
  Ответ превращается в список технологий, пропускает требования, не объясняет critical path и не связывает архитектуру с целями системы.
- Почему:
  Нет устойчивой структуры, кандидат опирается на знакомые паттерны и перескакивает между уровнями абстракции.
- Как детектить:
  Разговор хаотичен, не ясно, какой путь проходит запрос, trade-offs формальны, а observability и failure handling вспоминаются в конце или не вспоминаются вообще.
- Как исправлять:
  Вернуться к структуре: requirements, scope, architecture, critical path, deep dive, trade-offs, failure modes, metrics.

## Частые ошибки
- Начинать с конкретной модели или vector database.
- Не озвучивать assumptions при неясном prompt.
- Перечислять компоненты без data flow и request flow.
- Оставлять NFRs на самый конец.
- Говорить про качество слишком расплывчато.
- Не обсуждать fallback, observability и operating model.
- Завершать без метрик и плана эволюции.

## Метрики / как оценивать
- Coverage:
  покрыты ли requirements, architecture, trade-offs, failure modes и metrics.
- Coherence:
  согласованы ли assumptions, приоритеты и предложенная архитектура.
- Depth:
  выбран ли правильный deep dive, а не случайная техническая деталь.
- Practicality:
  реалистичны ли mitigation strategies и operating decisions.
- Communication quality:
  легко ли интервьюеру следить за ходом мысли.

## Вопросы на интервью
- В каком порядке лучше отвечать на AI system design question?
- Как выбрать, какой компонент брать в deep dive?
- Когда нужно делать assumptions, а не продолжать уточнения?
- Как меняется структура ответа для agentic system по сравнению с RAG assistant?
- Что делает ответ на AI system design интервью senior-level, а не generic?

## Связанные темы
- [requirements-clarification.md](./requirements-clarification.md)
- [non-functional-requirements.md](./non-functional-requirements.md)
- [bottleneck-analysis.md](./bottleneck-analysis.md)
- [../interview/answer-structure.md](../interview/answer-structure.md)
- [../interview/deep-dive-checklist.md](../interview/deep-dive-checklist.md)

## TODO / Deep dive
- Тайм-менеджмент для 30-, 45- и 60-минутных интервью.
- Примеры сильных и слабых ответов с разметкой по секциям.
- Паттерны whiteboard-объяснения для senior/staff interview.
