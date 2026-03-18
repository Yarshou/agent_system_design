# Основы SLA, SLO и SLI (SLA, SLO, SLI Basics)

## Что это
Показатель уровня сервиса (Service Level Indicator, SLI), целевой уровень сервиса (Service Level Objective, SLO) и соглашение об уровне сервиса (Service Level Agreement, SLA) описывают три разных уровня управления надёжностью:

- `SLI` — то, что система реально измеряет.
- `SLO` — инженерная цель для этого показателя.
- `SLA` — внешнее обязательство перед клиентом с коммерческими или юридическими последствиями.

Для AI-систем различие критично. Живой endpoint не означает, что пользователь получил ценность. Система может отвечать с `200 OK`, но выдавать hallucination, не находить источники, ломать tool call или завершать задачу слишком медленно. Поэтому Staff-level подход начинается не с uptime, а с user-visible outcome.

## Зачем это нужно
`SLI`, `SLO` и `SLA` нужны не для терминологии, а для принятия production-решений.

- `SLI` показывает, где именно система теряет пользователя.
- `SLO` определяет, какой уровень деградации команда считает допустимым.
- `SLA` фиксирует, что бизнес готов обещать клиенту и компенсировать при нарушении.

Если команда путает эти уровни, происходят три типовых сбоя:

- бизнес обещает больше, чем engineering умеет поддерживать;
- engineering оптимизирует то, что легко считать, а не то, что важно пользователю;
- release process не связан с реальным состоянием системы.

В AI это происходит особенно часто. Можно держать высокий availability, но проигрывать по grounded answer rate, citation correctness или task completion rate. С точки зрения пользователя сервис будет ненадёжным, хотя классические infra dashboards останутся зелёными.

## Как это работает
Правильная последовательность такая: сначала `SLI`, потом `SLO`, потом `error budget`, и только после этого — `SLA`.

1. Выбрать meaningful `SLI`.
   Метрика должна отражать результат, который видит пользователь. Для AI этого недостаточно делать на уровне process health или HTTP status.
2. Построить `SLO` поверх `SLI`.
   Нужны целевое значение, окно измерения, популяция и правило агрегации. Пример: `99.5%` successful task completion за rolling 30 days для paid tenants.
3. Рассчитать `error budget`.
   Error budget показывает, сколько деградации команда может допустить до того, как release velocity нужно ограничивать.
4. Привязать `SLO` к операциям.
   `SLO` должен влиять на alerting, canary rollout, model rollout, release gating, incident escalation и capacity planning.
5. Поднимать в `SLA` только то, что организация реально умеет защищать.
   Если метрика шумная, трудно интерпретируется или не имеет чёткого remediation path, её нельзя обещать внешне.

Рабочий принцип: `SLO` — это механизм управления системой, а не цифра для слайда.

## Ключевые компоненты / параметры
- Определение индикатора:
  что измеряется, что считается успехом и какой результат считается user-visible failure.
- Окно измерения:
  минута, час, rolling 7 days, rolling 30 days.
- Популяция:
  все запросы, premium tenants, конкретный регион, только write-actions, только end-to-end task sessions.
- Целевое значение:
  например `99.9%`, `p95 < 2s`, grounded answer rate выше `95%`.
- Error budget:
  допустимый объём неуспеха в выбранном окне.
- Scope обязательства:
  какие клиенты, модели, регионы, тарифы и сценарии покрываются.
- Метод измерения:
  online telemetry, offline evaluation, human review, sampling, replay.

Если не зафиксировать популяцию и метод измерения, команда будет спорить не о надёжности, а о том, какие данные считать «правильными».

## Trade-offs
- Более жёсткий `SLO` требует большего redundancy, более дорогой capacity headroom и более строгого release control.
- Более жёсткий latency `SLO` часто вынуждает уменьшать model size, ограничивать context window, сокращать retrieval depth и снижать quality ceiling.
- Более жёсткий quality `SLO` увеличивает стоимость evaluation, retrieval infrastructure, reranking и human review.
- Чем больше `SLI`, тем выше наблюдаемость, но тем сложнее ownership и тем легче утонуть в шуме.
- Infra-centric `SLI` дешевле и стабильнее, но они плохо ловят AI-specific failures.
- Quality-centric `SLI` ближе к пользовательской ценности, но их труднее автоматизировать, валидировать и защищать в `SLA`.
- Широкий `SLA` повышает доверие клиента, но резко увеличивает коммерческий риск, стоимость operations и давление на incident response.

Жёсткий `SLO` почти всегда означает три вещи: выше стоимость, медленнее итерации, сложнее архитектура.

## Как выбирать
Начинать нужно не с доступных метрик, а с вопроса: что для пользователя означает «система сработала».

- Для базового health нужны availability и latency `SLI`.
- Для AI assistant нужны quality `SLI`, потому что корректность ответа важнее факта ответа.
- Для agentic systems нужны workflow `SLI`, потому что пользователь покупает не текст, а выполнение задачи.
- Для `SLA` подходят только те показатели, которые можно стабильно измерять, объяснять и исправлять.

Практическое правило:

- выбрать 3–5 высокосигнальных `SLI`;
- задать реалистичные `SLO` по ним;
- связать их с operational policy;
- не превращать каждый внутренний `SLO` во внешний `SLA`.

## AI-specific SLIs
Классические `SLI` вроде availability и latency обязательны, но для AI-систем они недостаточны. Они показывают, доступен ли pipeline, но не показывают, решил ли он задачу корректно.

Для AI-систем полезны следующие `SLI`:

- Grounded answer rate:
  доля ответов, которые подтверждаются retrieval context или разрешёнными источниками.
- Hallucination rate:
  доля ответов с неподтверждёнными или ложными утверждениями.
- Citation correctness:
  доля ответов, где ссылка существует, релевантна и поддерживает конкретное утверждение.
- Tool success rate:
  доля tool invocations, завершившихся корректно и приведших к полезному результату.
- Task completion rate:
  доля пользовательских сессий, в которых задача решена end-to-end.
- Retrieval success rate:
  доля запросов, где система нашла достаточный контекст для качественного ответа.
- Fallback recovery rate:
  доля запросов, спасённых fallback path без user-visible failure.
- Human review pass rate:
  доля ответов, проходящих экспертную проверку по заданному rubric.

Почему классических `SLI` недостаточно:

- availability не ловит hallucination;
- latency не показывает, был ли ответ полезным;
- HTTP success rate не отражает провал tool chain;
- infra health не измеряет доверие к ответу.

Если измерять только классические метрики, команда оптимизирует throughput и uptime, а пользователь продолжает получать ненадёжную систему.

## Decision heuristics (SLO-driven engineering)
`SLO` должен напрямую влиять на архитектуру. Если связь `SLO -> design decision` не сформулирована, `SLO` не управляет системой.

- Если success-rate `SLO` строгий, например `99.9%`:
  нужны redundancy, fallback models, retries, timeout budgets, circuit breakers и graceful degradation.
- Если latency `SLO` строгий:
  приходится уменьшать model size, ограничивать context, снижать retrieval depth, агрессивнее использовать caching и precomputation.
- Если quality `SLO` строгий:
  нужно улучшать retrieval coverage, добавлять reranking, вводить policy checks, human review или gated automation.
- Если tool success `SLO` строгий:
  нужны идемпотентные tools, compensating actions, better schema validation и isolation между tool failures и user response path.
- Если citation correctness `SLO` строгий:
  нужен answer generation с mandatory grounding, citation post-validation и отказ от ответа при слабом evidence.

Прямая связь выглядит так:

- `SLO` на availability влияет на redundancy, multi-region design, provider failover, queue buffering.
- `SLO` на latency влияет на model class, prompt size, caching strategy, autoscaling thresholds.
- `SLO` на quality влияет на retrieval stack, reranker, evaluator pipeline, human-in-the-loop.
- `SLO` на task completion влияет на orchestration reliability, workflow state machine, retry semantics, tool isolation.

Staff-level reasoning звучит так: «У нас `p95 < 2s` и `99.5%` task completion, поэтому я не могу позволить unlimited context, single-provider inference и synchronous dependency chain без fallback».

## Error budget as a control system
Error budget — это объём допустимого нарушения `SLO` в заданном окне. Если `SLO` равен `99.9%` за 30 дней, то error budget составляет `0.1%` неуспешных событий в этом окне.

Смысл error budget не в отчётности, а в управлении скоростью изменений.

Что он контролирует:

- релизы;
- эксперименты;
- обновления моделей;
- rollout новых prompt policies;
- изменение retrieval и tool pipelines.

Как он используется:

- Если budget расходуется медленно, команда может продолжать shipping, запускать experiments и делать model refresh.
- Если burn rate растёт, риск нарушения `SLO` становится выше, и release policy должна становиться строже.
- Если budget почти исчерпан, shipping новых фич нужно останавливать и переводить команду на reliability work.

Когда нужно перестать shipping features:

- burn rate показывает, что budget закончится до конца окна;
- серия инцидентов указывает на структурную, а не случайную деградацию;
- canary или staged rollout уже ухудшает `SLI` на значимой популяции;
- новая модель улучшает quality локально, но ломает global success rate или latency.

Когда нужно приоритизировать reliability:

- budget сгорает быстрее нормы;
- есть повторяемая деградация по одному и тому же dependency path;
- quality `SLI` ухудшаются после каждого model update;
- команда компенсирует системную проблему ручными операциями.

Как команды используют burn rate:

- высокий краткосрочный burn rate нужен для быстрых алертов;
- долгосрочный burn rate нужен для понимания, успеет ли команда выйти за пределы monthly budget;
- сравнение short-window и long-window burn rate позволяет отличить резкий инцидент от медленного структурного ухудшения.

Правило управления простое:

- budget есть — можно ускорять изменения;
- budget быстро горит — нужно ограничивать риск;
- budget исчерпан — надёжность важнее roadmap velocity.

## Production reality
В реальной AI-системе `SLO` редко рождаются точными. На ранней стадии команда почти всегда нарушает целевые значения, а сами метрики часто шумные, неполные и спорные.

Типичная production reality:

- в early stage quality измеряется через прокси, а не через идеальную истину;
- offline evaluation и online behavior расходятся;
- human review дорогой и медленный;
- одна и та же модель ведёт себя по-разному по tenant, domain и prompt distribution;
- user feedback запаздывает и часто смещён к негативным кейсам.

Как команды аппроксимируют quality:

- используют sampling с ручной разметкой;
- строят rubric-based evaluation;
- сравнивают answer against retrieval evidence;
- измеряют task completion по косвенным signals;
- используют model-as-judge только как вспомогательный сигнал, а не как единственный источник истины.

Как команды итерируют по `SLI`:

- сначала запускают грубые, но измеримые метрики;
- проверяют, коррелируют ли они с жалобами пользователей и business outcomes;
- убирают шумные метрики без actionability;
- уточняют success definition по сегментам и use case;
- отделяют exploratory metrics от production `SLI`.

Ключевой trade-off:

- measurable metrics легче автоматизировать и защищать;
- meaningful metrics лучше отражают пользовательскую боль;
- Staff-level команда ищет пересечение этих множеств, а не выбирает крайность.

## System design impact
`SLO` должен менять архитектуру. Если архитектура не меняется, `SLO` существует только на бумаге.

Как `SLO` влияет на ключевые решения:

- Model choice:
  жёсткий latency `SLO` толкает к меньшим моделям или к tiered model selection; жёсткий quality `SLO` толкает к более сильной модели или multi-stage pipeline.
- Fallback design:
  строгий success-rate `SLO` требует fallback model, fallback prompt, fallback retrieval mode или safe refusal path.
- Multi-provider routing:
  строгий availability `SLO` делает single-provider architecture слишком рискованной; появляется routing по health, cost и latency.
- Caching strategy:
  строгий latency `SLO` делает semantic caching, response caching и retrieval caching не оптимизацией, а необходимостью.
- Autoscaling:
  если latency `SLO` tight, autoscaling должен реагировать до saturation, а не после него; иначе queueing delay съедает budget.
- Queue design:
  если допустима асинхронность, часть тяжёлых workflow нужно уводить в background, чтобы не сжигать interactive latency budget.
- Retrieval architecture:
  quality `SLO` часто требует hybrid search, reranking, better chunking и domain-specific indexing.
- Safety path:
  если system обязана не выдавать unsupported claims, refusal path и evidence threshold становятся частью reliability architecture.

На интервью это нужно проговаривать явно: `SLO` не живёт отдельно от design choices, он объясняет, почему система именно такая.

## System design perspective
- Где это находится в архитектуре:
  В обсуждении reliability, observability, release policy, capacity planning и customer commitments.
- С чем взаимодействует:
  С [non-functional-requirements.md](./non-functional-requirements.md), [bottleneck-analysis.md](./bottleneck-analysis.md), [../08-observability/llm-metrics.md](../08-observability/llm-metrics.md) и [../08-observability/alerting.md](../08-observability/alerting.md).
- На какие решения влияет:
  На fallback strategy, multi-provider routing, model selection, canary rollout, release gating, error budget policy, caching, autoscaling и степень redundancy.

## Failure modes
- Система формально держит uptime, но не решает задачу пользователя.
  Как это выглядит в метриках:
  availability зелёный, а grounded answer rate, task completion rate или citation correctness падают.
  Как исправлять:
  переносить фокус с infra-only `SLI` на user-visible `SLI`, вводить quality gates и end-to-end measurements.

- `SLO` слишком строгий для стадии продукта.
  Как это выглядит в метриках:
  budget горит почти постоянно, релизы блокируются, команда живёт в perpetual stabilization mode.
  Как исправлять:
  понизить target до реалистичного уровня, сегментировать `SLO` по tier-1 flows и не пытаться одинаково защищать все use cases.

- `SLI` определён неправильно.
  Как это выглядит в метриках:
  команда улучшает measured success, но жалобы пользователей не снижаются.
  Как исправлять:
  менять success definition, валидировать метрику на user pain и исключать vanity metrics.

- Команда обещает `SLA`, который не умеет операционно поддерживать.
  Как это выглядит в метриках:
  регулярные нарушения обязательств, ad hoc incident handling, спорные расчёты компенсаций.
  Как исправлять:
  сужать `SLA`, добавлять scope boundaries, улучшать observability и только потом расширять внешние обязательства.

- Ошибки dependency chain маскируются ретраями.
  Как это выглядит в метриках:
  apparent success rate стабилен, но latency и cost растут, а burn rate ухудшается в peak hours.
  Как исправлять:
  считать retries отдельно, вводить dependency-level `SLI`, budget per layer и circuit breakers.

- Модель обновилась без защиты quality `SLO`.
  Как это выглядит в метриках:
  latency и infra health нормальные, но hallucination rate и citation correctness деградируют после rollout.
  Как исправлять:
  делать canary по quality signals, staged rollout, shadow evaluation и rollback policy для model updates.

## Частые ошибки
- Говорить `SLA`, когда имеется в виду внутренний `SLO`.
- Считать uptime единственной метрикой надёжности.
- Пытаться дать один `SLO` на все сценарии, tenants и user tiers.
- Игнорировать quality и workflow success в AI-системах.
- Выбирать `SLI`, которые удобны для telemetry, но не отражают user-visible outcome.
- Поднимать в `SLA` шумные или плохо интерпретируемые quality metrics.
- Не связывать `SLO` с release policy, rollout policy и incident response.

## Метрики / как оценивать
- Availability `SLI`:
  successful request rate, timeout rate, dependency success rate.
- Latency `SLI`:
  `p95 response latency`, first-token latency, tool round-trip latency, end-to-end workflow latency.
- Quality `SLI`:
  grounded answer rate, hallucination rate, citation correctness, extraction accuracy, human review pass rate.
- Workflow `SLI`:
  completed task rate, tool success rate, fallback recovery rate, retry-assisted completion rate.
- `SLO` health:
  burn rate, remaining error budget, violation frequency by tenant, model version, region or feature flag.

Нужно разделять:

- online `SLI` для управления production;
- offline eval metrics для model comparison;
- diagnostic metrics для root cause analysis.

Смешивание этих слоёв приводит к плохим operational decisions.

## Вопросы на интервью
- В чём разница между `SLI`, `SLO` и `SLA` для production AI assistant?
- Почему uptime endpoint недостаточен как метрика надёжности generative AI system?
- Какие AI-specific `SLI` ты бы выбрал для enterprise RAG assistant и почему?
- Как error budget должен влиять на rollout новых моделей, промптов и retrieval logic?
- В каких случаях строгий `SLO` требует менять архитектуру, а не только мониторинг?
- Когда внутренний `SLO` нельзя поднимать до внешнего `SLA`?

## How to stand out in interview (SLO section)
Слабый кандидат:

- формально определяет `SLI`, `SLO`, `SLA`;
- перечисляет availability и latency;
- не связывает метрики с решениями.

Сильный кандидат:

- связывает `SLI` с пользовательским опытом;
- объясняет, почему для AI нужны quality и workflow metrics;
- показывает, как `SLO` влияет на alerting и rollout.

Staff-level кандидат:

- использует `SLO` как инструмент управления release policy;
- объясняет error budget как control system;
- связывает `SLO` с fallback strategy, provider routing, autoscaling и model rollout policy;
- описывает поведение системы при деградации, а не только steady state;
- показывает, когда нужно остановить shipping features и переключиться на reliability work.

Хороший interview signal звучит так: «Я не просто назову `99.9%`, я объясню, сколько это даёт error budget, какие архитектурные решения из этого следуют и когда я остановлю rollout новой модели».

## Связанные темы
- [non-functional-requirements.md](./non-functional-requirements.md)
- [bottleneck-analysis.md](./bottleneck-analysis.md)
- [../08-observability/llm-metrics.md](../08-observability/llm-metrics.md)
- [../08-observability/alerting.md](../08-observability/alerting.md)
- [../07-scalability-and-reliability/fallback-strategies.md](../07-scalability-and-reliability/fallback-strategies.md)

## TODO / Deep dive
- Наборы `SLI` для chat, RAG, extraction и agentic systems.
- Шаблоны error budget policy для AI platform teams.
- Подходы к multi-window burn-rate alerting.
- Принципы выбора quality-метрик, которые можно поднимать до уровня `SLA`.
