# Уточнение требований (Requirements Clarification)

## Что это
Уточнение требований (Requirements Clarification) — это этап, на котором расплывчатый запрос вроде «спроектируй enterprise AI assistant» превращается не просто в понятную постановку задачи, а в набор решений, которые ограничивают допустимую архитектуру.

Для AI system design это не вводная формальность и не список вежливых вопросов. Это механизм, который определяет:
- что система вообще должна делать и что она делать не должна;
- где находится source of truth;
- можно ли доверять ответу модели без проверки;
- какие компоненты обязательны, а какие являются избыточностью;
- какой failure mode допустим, а какой является production incident.

Одна и та же базовая технология, например большие языковые модели (Large Language Models, LLMs), может лежать под customer support assistant, coding copilot и internal research assistant. Но архитектура будет разной, потому что различаются grounding, latency budget, freshness, risk, authority boundary и operating model.

## Зачем это нужно
Слабые дизайны почти всегда ломаются не потому, что кандидат не знает названия компонентов, а потому что он проектирует систему под шаблон, а не под реальные ограничения. Уточнение требований нужно, потому что именно оно определяет архитектуру:

- определяет, нужен ли realtime inference или допустим asynchronous flow;
- показывает, нужен ли retrieval (извлечение контекста) вообще, и если нужен, то из каких источников;
- задаёт главный ограничитель: latency, quality, cost, safety, privacy или compliance;
- определяет, нужен ли human-in-the-loop как обязательный control point или только как fallback;
- показывает, где находится реальная сложность: model serving, data freshness, access control, tool execution, evaluation или governance;
- отделяет user-facing проблему от implementation detail, чтобы не проектировать дорогую и ненужную систему.

На интервью это особенно важно: сильный кандидат сначала сужает пространство решений, затем делает assumptions, затем связывает требования с архитектурой. Слабый кандидат сразу говорит «добавим vector database, orchestration и caching», ещё не поняв, меняют ли эти компоненты outcome.

## Как это работает
Практически уточнение требований идёт от продукта к ограничениям, а от ограничений к архитектуре.

1. Определить основного пользователя и его job-to-be-done.
   Нужно понять, кто пользуется системой, в каком контексте, что именно он пытается достичь и что считается завершённой задачей. Без этого невозможно понять, нужна ли conversational system, workflow engine или просто high-quality retrieval.
2. Зафиксировать core task.
   Это может быть generation, question answering, summarization, extraction, ranking, classification, tool use или orchestration агентного workflow. Тип задачи сразу влияет на выбор модели, evaluation и формат output contract.
3. Уточнить входы, выходы и режим взаимодействия.
   Какие данные приходят на вход, что должно выйти на выходе, обязателен ли grounding, сколько длится сессия, нужен ли memory layer, синхронная это система или асинхронная.
4. Разделить must-have и nice-to-have.
   Это защищает от overengineering. Архитектура должна в первую очередь обслуживать то, без чего система не имеет ценности, а не все потенциальные улучшения.
5. Сделать явными нефункциональные требования (Non-Functional Requirements).
   Нужно спросить про latency budget, throughput, availability, cost ceiling, privacy, security, residency и compliance. Эти параметры часто сильнее влияют на дизайн, чем сама модель.
6. Превратить «хорошее качество» в измеримый набор свойств.
   Например: factuality, groundedness, hallucination rate, citation accuracy, task success rate, deflection rate, human acceptance rate, action success rate.
7. Уточнить границы данных и полномочий системы.
   Какие источники являются source of truth, как часто они обновляются, кто имеет доступ, какие документы можно индексировать, может ли система выполнять действия от лица пользователя.
8. Явно зафиксировать assumptions.
   Если часть данных не дана, нужно озвучить разумные предположения, отметить риск и двигаться дальше. Это не слабость, а способ управлять неопределённостью и не зависнуть в бесконечном clarification loop.

## Ключевые компоненты / параметры
- Пользовательский сегмент: внешний пользователь, внутренний сотрудник, аналитик, разработчик, оператор, compliance reviewer.
- Тип задачи: `Q&A`, summarization, extraction, generation, search, recommendation, tool use, automation.
- Режим взаимодействия: one-shot, conversational, batch, event-driven, copilot-in-the-loop.
- Контракт входа и выхода: текст, документы, изображения, structured data, ranking, API-actions, draft artifacts.
- Требования к качеству: точность, полнота, groundedness, style control, safety, determinism, reproducibility.
- Характеристики данных: freshness, ownership, trust level, update frequency, access model, retention, lineage.
- Профиль нагрузки: requests per second, concurrency, burst pattern, token volume, long-context share.
- Риск-профиль: data leakage, harmful output, financial loss, policy violation, incorrect action execution.
- Ограничения: latency, availability, cost, deployment model, geography, residency, compliance.
- Метрики успеха: task completion rate, resolution rate, adoption, escalation rate, override rate, citation correctness.

## Architecture-driving questions
Это самый полезный набор вопросов на интервью: не любые уточнения, а только те, которые меняют архитектуру.

### Model choice
- Нужна ли latency на уровне `<2s` для user-facing ответа?
  Архитектурное влияние: ограничивает размер модели, глубину reasoning pipeline, объём context window и число дополнительных стадий перед генерацией.
- Нужна ли глубокая reasoning depth или достаточно fast pattern completion?
  Архитектурное влияние: определяет, нужен ли более сильный reasoning model, multi-step decomposition, planner-executor pattern или достаточно small/medium model.
- Требуется ли multimodal input или output?
  Архитектурное влияние: меняет класс модели, preprocessing pipeline и стоимость inference.
- Нужна ли строгая format adherence: JSON, schema-bound output, tool arguments?
  Архитектурное влияние: может потребовать constrained decoding, validation layer, repair loop и model selection по structured output reliability.

### Retrieval (RAG)
- Нужны ли ответы только на основе внешних или внутренних источников?
  Архитектурное влияние: если да, нужен Retrieval-Augmented Generation (RAG), indexing pipeline, access-aware retrieval и grounding policy.
- Насколько свежими должны быть данные: минуты, часы, дни, недели?
  Архитектурное влияние: определяет, нужен ли near-real-time indexing, streaming ingestion, cache invalidation и отказ от статических embeddings.
- Достаточно ли top-k retrieval, или нужен reranking и multi-hop retrieval?
  Архитектурное влияние: меняет retrieval depth, latency budget и сложность search stack.
- Обязательны ли цитаты (citations) и трассируемость ответа?
  Архитектурное влияние: нужен citation layer, source attribution и запрет на ungrounded generation в чувствительных сценариях.

### Interaction model
- Система работает в real-time или допустим asynchronous execution?
  Архитектурное влияние: определяет synchronous API против job queue, webhook/callback pattern, progress tracking и timeout strategy.
- Сценарий single-turn или conversational?
  Архитектурное влияние: влияет на memory strategy, session state, summarization of history и стоимость long-lived context.
- Модель только отвечает или ещё и выполняет действия?
  Архитектурное влияние: добавляет tool execution layer, permission checks, idempotency, rollback и audit trail.
- Пользователь ожидает draft, final answer или interactive co-pilot behavior?
  Архитектурное влияние: определяет UX contract, streaming, interruptibility и granularity промежуточных шагов.

### Risk & safety
- Что происходит, если модель ошибается?
  Архитектурное влияние: если цена ошибки высока, нужны guardrails, constrained generation, policy checks, human review и safe fallback.
- Допустим ли ответ без grounding?
  Архитектурное влияние: если нет, генерация должна быть restricted-to-evidence, а unsupported queries должны отклоняться.
- Нужен ли human-in-the-loop как обязательный этап?
  Архитектурное влияние: добавляет approval workflow, review queue, SLA для человека и audit logging.
- Есть ли требования по privacy, compliance, residency или explainability?
  Архитектурное влияние: меняет deployment model, data isolation, logging policy, retention и vendor choice.

### Scale
- Какой ожидается traffic: средний, peak, burst?
  Архитектурное влияние: влияет на autoscaling, admission control, rate limiting и capacity planning.
- Какая concurrency и токеновая нагрузка на запрос?
  Архитектурное влияние: определяет bottleneck в model serving, необходимость batching, caching и cost controls.
- Какой процент запросов требует long context или retrieval-heavy processing?
  Архитектурное влияние: меняет storage strategy, chunking, prompt budget и split между cheap path и expensive path.
- Сколько стоит ошибка в cost estimation?
  Архитектурное влияние: при высоком token volume обязательны quotas, usage governance, caching и model tiering.

## Decision heuristics (requirements → architecture)
Ниже не абстрактные советы, а прямые эвристики перевода требований в дизайн.

- Если ответы должны быть grounded в internal data:
  → использовать RAG;
  → ввести access-aware retrieval;
  → требовать citations;
  → ограничить генерацию данными из approved sources;
  → добавить fallback «insufficient evidence».
- Если freshness требований измеряется минутами или часами:
  → строить incremental ingestion;
  → уменьшать reliance на offline preprocessing;
  → проектировать cache invalidation;
  → не полагаться только на периодический reindex.
- Если latency budget `<2s`:
  → ограничивать context size;
  → сокращать retrieval depth;
  → использовать smaller/faster models;
  → убирать необязательные стадии вроде expensive reranking;
  → применять caching и precomputation.
- Если качество важнее latency:
  → допускать deeper retrieval;
  → добавлять reranking;
  → использовать larger models;
  → расширять context window;
  → разрешать multi-stage generation pipeline.
- Если система выполняет actions:
  → добавлять permission layer;
  → вводить confirmation/approval для risky operations;
  → проектировать idempotency и rollback;
  → вести audit logging;
  → отделять planning от execution.
- Если ошибка модели дорогая:
  → запрещать silent failure;
  → включать uncertainty handling;
  → вводить human review или explicit approval;
  → строить safe fallback path;
  → измерять policy violation и false acceptance.
- Если есть multi-tenant или sensitive data:
  → проектировать tenant isolation;
  → ограничивать retrieval по ACL;
  → фильтровать logs и traces;
  → учитывать encryption, retention и residency.
- Если нагрузка большая, а большинство запросов простые:
  → строить tiered serving;
  → направлять cheap requests в fast path;
  → оставлять expensive reasoning только для minority path;
  → добавлять admission control и quotas.

## Requirement → Architecture mapping
- Высокая чувствительность к latency → small/fast models, shallow pipelines, aggressive caching, streaming, ограниченный context.
- Высокое требование к качеству → deeper retrieval, reranking, larger context, stronger models, evaluation loop.
- Высокий риск ошибки → guardrails, policy enforcement, human review, approval workflow, audit trail.
- Требование grounded answers → RAG, source control, citations, evidence-based generation, refusal on missing evidence.
- Высокая свежесть данных → incremental indexing, low-latency ingestion, cache invalidation, online retrieval.
- Высокий traffic и concurrency → autoscaling, model multiplexing, batching, rate limiting, quota management.
- Выполнение действий от лица пользователя → permission layer, action sandboxing, rollback, idempotency keys, execution logs.
- Жёсткие compliance constraints → private deployment, tenant isolation, data minimization, restricted observability, policy-aware storage.
- Conversational usage → session state, memory summarization, context compaction, conversation policy.
- Batch/offline scenario → queue-based architecture, asynchronous workers, retry policy, throughput optimization вместо user-facing latency optimization.

## Trade-offs
- Больше уточняющих вопросов даёт более точный дизайн, но расходует интервью-время. Нужно задавать не все вопросы, а только architecture-changing questions.
- Ранние assumptions ускоряют разговор, но могут увести дизайн в неверную сторону. Поэтому assumptions нужно делать явно и привязывать к решениям.
- Сильное сужение scope повышает качество ответа, но может скрыть критичный edge case. Staff-level кандидат умеет сузить scope, не потеряв системные риски.
- Жёсткий safety flow снижает риск, но увеличивает latency, операционную сложность и стоимость обработки.
- Поддержка нескольких user segments делает систему полезнее, но почти всегда требует tenant-aware behavior, policy branching и более сложной evaluation matrix.
- Универсальная архитектура выглядит впечатляюще, но часто хуже оптимизирована под реальную primary path.

## Как выбирать
Уточнять нужно в том порядке, в котором требования сильнее всего меняют архитектуру.

- Если неясен сам продукт, сначала уточнять пользователя, job-to-be-done и основной сценарий.
- Если домен чувствительный, сначала уточнять risk, compliance, authority boundary и data boundaries.
- Если система user-facing, сначала уточнять latency budget, interaction model и whether streaming matters.
- Если это retrieval-heavy система, сначала уточнять source of truth, freshness, trust level и access model.
- Если система выполняет действия, сначала уточнять approval flow, rollback strategy, blast radius и audit requirements.

Хорошая эвристика: первым делом выяснять то, что меняет один из пяти слоёв архитектуры:
- выбор модели;
- выбор data layer;
- необходимость retrieval;
- необходимость human review;
- требования к reliability, observability и fallback.

Ещё одна полезная эвристика: если вопрос не меняет архитектуру, его ценность во время интервью низкая. Например, вопрос «какой UI?» часто менее важен, чем «может ли система отвечать без citations?» или «может ли она выполнять write-actions?».

## System design perspective
- Где это находится в архитектуре:
  В самом начале design discussion и затем повторно перед deep dive по критичным компонентам. Clarification phase не заканчивается полностью после первых вопросов; она продолжается, когда вскрываются новые ограничения.
- С чем взаимодействует:
  С [non-functional-requirements.md](./non-functional-requirements.md), [sla-slo-sli-basics.md](./sla-slo-sli-basics.md), [bottleneck-analysis.md](./bottleneck-analysis.md) и общей структурой интервью-ответа.
- На какие решения влияет:
  На выбор модели, retrieval-стратегию, chunking, caching, orchestration, memory layer, human-in-the-loop, tool execution, evaluation pipeline, observability, security controls и rollout strategy.

## Production reality
В реальных системах требования почти никогда не приходят полными, непротиворечивыми и стабильными.

- Требования часто неполные: продукт формулирует желаемый UX, но не знает operational constraints.
- Требования часто неверные: stakeholder может просить «real-time assistant», хотя бизнес-процесс терпит async flow.
- Требования часто конфликтуют: product хочет quality и feature breadth, infra хочет cost control и reliability, legal хочет ограничения на данные и retention.
- Требования меняются со временем: сначала нужен chat assistant, потом tool execution, потом citations, потом compliance review.

Инженерный подход в production состоит не в ожидании идеальной постановки, а в управлении неопределённостью:
- делать assumptions явно и помечать их как temporary design inputs;
- строить architecture around primary constraints, а не around hypothetical future scope;
- проектировать expansion points только там, где change is likely;
- регулярно пересматривать initial assumptions после запуска и первых production signals.

Сильный инженер не говорит «требования неясны, поэтому дизайн невозможен». Он говорит: «Я фиксирую следующие assumptions, потому что без них нельзя выбрать retrieval, latency path и risk controls; если assumptions изменятся, вот какие компоненты придётся пересмотреть».

## Failure modes
- Неверные требования → неверная архитектура.
  Как проявляется: строится complex RAG system там, где задача решалась classification/routing; или, наоборот, делается generic chatbot без grounding для regulated domain.
  Как детектить рано: ключевые компоненты нельзя связать с user value; интервьюер задаёт один новый факт, и половина дизайна становится ненужной.
  Как исправлять: вернуться к primary use case, выкинуть необязательные слои, перепривязать каждый компонент к конкретному requirement.
- Скрытые ограничения → система ломается позже.
  Как проявляется: latency внезапно не проходит SLA, данные нельзя хранить в общем индексе, tool execution запрещён policy.
  Как детектить рано: в обсуждении отсутствуют вопросы про compliance, access model, data freshness, authority boundary.
  Как исправлять: явно перечислить unknowns, сделать assumptions, показать alternative architecture для другого набора ограничений.
- Отсутствие risk analysis → production incidents.
  Как проявляется: hallucinated answers попадают клиентам, модель запускает неверные actions, sensitive data утекает в prompt/logging pipeline.
  Как детектить рано: кандидат обсуждает happy path, но не может назвать blast radius ошибки и кто несёт ответственность за final output.
  Как исправлять: добавить risk tiering, guardrails, approval flow, safe fallback и audit logging.
- Неразделение must-have и nice-to-have → overengineering.
  Как проявляется: система перегружена memory, agents, reranking, evaluators и orchestration без доказанной необходимости.
  Как детектить рано: много компонентов, но нет ясного ответа, какую requirement решает каждый.
  Как исправлять: выделить primary path и secondary enhancements, упростить v1 architecture.
- Неявные assumptions → спорная архитектура.
  Как проявляется: дизайн выглядит логично только в голове кандидата, но не выдерживает смены одного скрытого допущения.
  Как детектить рано: решения формулируются как будто все исходные данные известны, хотя это не так.
  Как исправлять: проговорить assumptions вслух и связать их с архитектурой: «если latency strict, беру fast path; если нет, могу позволить deeper retrieval».

## Частые ошибки
- Начинать с выбора `LLM`, vector database или agent framework до формулировки primary requirement.
- Не разделять product goal, system behavior и implementation detail.
- Спрашивать только про масштаб и игнорировать quality, safety, governance и authority boundary.
- Не различать latency для user-facing flow и latency для offline ingestion/evaluation pipeline.
- Оставлять термин «качество» неопределённым и не переводить его в measurable properties.
- Не озвучивать assumptions там, где исходных данных недостаточно.
- Собирать длинный список generic questions вместо architecture-driving questions.
- Не показывать, как один изменённый requirement перестраивает дизайн.

## Как to stand out in interview (requirements phase)
Слабый кандидат:
- задаёт generic questions, которые мало что меняют в архитектуре;
- быстро прыгает к знакомому паттерну;
- говорит о компонентах раньше, чем о требованиях;
- не фиксирует assumptions.

Сильный кандидат:
- задаёт architecture-changing questions;
- группирует требования по влиянию на модель, данные, latency, safety и scale;
- явно разделяет must-have и nice-to-have;
- проговаривает assumptions и строит дизайн поверх них.

Staff-level кандидат:
- замечает скрытые ограничения ещё до того, как интервьюер их озвучит;
- переформулирует задачу так, чтобы обсуждать system constraints, а не только feature request;
- управляет направлением разговора через приоритизацию неизвестных;
- показывает несколько архитектурных веток и объясняет, какое requirement переключает одну ветку на другую;
- демонстрирует не просто знание компонентов, а умение снижать неопределённость и управлять risk/cost/quality trade-offs.

Практический признак Staff-level поведения: кандидат не просто спрашивает «нужен ли RAG?», а спрашивает «может ли система отвечать без опоры на approved internal sources, и что считается incident, если модель ошибётся?». Это сразу переводит разговор в плоскость architecture-defining constraints.

## Метрики / как оценивать
- Доля ключевых архитектурных решений, которые напрямую выводятся из требований.
- Количество критичных unknowns, оставшихся после clarification phase.
- Качество приоритизации: что является must-have, а что optional.
- Согласованность между stated requirements и proposed architecture.
- Явность assumptions и качество их обоснования.
- Способность объяснить, какое изменённое требование перестроит модель, retrieval или safety architecture.

## Вопросы на интервью
- Какой уточняющий вопрос сильнее всего изменит архитектуру enterprise copilot и почему?
- Как поменяется дизайн, если ассистент может отвечать только на основе approved internal documents?
- Какие assumptions безопасно сделать, если интервьюер не дал цифры по latency и traffic?
- Как превратить «высокое качество ответа» в инженерно измеримую цель?
- В какой момент нужно перестать уточнять и перейти к дизайну?
- Какие hidden constraints вы бы проверили до выбора `LLM` или RAG stack?

## Связанные темы
- [non-functional-requirements.md](./non-functional-requirements.md)
- [sla-slo-sli-basics.md](./sla-slo-sli-basics.md)
- [system-design-answer-framework.md](./system-design-answer-framework.md)
- [../interview/clarifying-questions.md](../interview/clarifying-questions.md)
- [../QUESTION_BANK.md](../QUESTION_BANK.md)

## TODO / Deep dive
- Чеклисты уточнения требований для chat systems, copilots, agents и batch AI systems.
- Примеры того, как одно изменённое требование перестраивает архитектуру.
- Библиотека хороших default assumptions для интервью.
- Набор canonical requirement patterns: low-latency assistant, high-risk copilot, internal knowledge bot, action-taking agent.
