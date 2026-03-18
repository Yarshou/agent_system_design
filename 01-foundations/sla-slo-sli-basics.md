# Основы SLA, SLO и SLI (SLA, SLO, SLI Basics)

## Что это
Показатель уровня сервиса (Service Level Indicator, SLI), целевой уровень сервиса (Service Level Objective, SLO) и соглашение об уровне сервиса (Service Level Agreement, SLA) — это связанные, но разные понятия:

- `SLI` — это измеримый показатель.
- `SLO` — это внутренняя целевая планка для этого показателя.
- `SLA` — это внешнее обязательство перед клиентом, обычно с последствиями при нарушении.

Для AI-систем разница особенно важна, потому что простая доступность endpoint не равна полезности системы. Endpoint может быть «жив», но при этом отвечать слишком медленно, некачественно или небезопасно.

## Зачем это нужно
Эти термины создают общий язык между engineering, product, operations и business.

- `SLI` показывает, что реально происходит в системе.
- `SLO` задаёт инженерную цель.
- `SLA` описывает, что компания обещает внешнему пользователю.

Если путать эти уровни, то команда либо обещает слишком много, либо измеряет не то, что чувствует пользователь. В AI-системах это особенно опасно: можно держать высокий uptime, но при этом иметь плохую groundedness, высокий timeout rate или нестабильный tool success rate.

## Как это работает
Правильный порядок такой: сначала `SLI`, потом `SLO`, и только затем — при необходимости — `SLA`.

1. Выбрать meaningful SLI.
   Метрика должна отражать пользовательское поведение, а не только состояние инфраструктуры. Например: success rate, `p95 latency`, grounded answer rate, retrieval success rate, tool completion rate.
2. Построить SLO поверх SLI.
   Нужно задать целевое значение и окно измерения, например: `99.5%` успешных запросов за 30 дней или `p95 < 2s`.
3. Определить error budget.
   Error budget показывает, сколько деградации команда может допустить до того, как придётся замедлить релизы или заняться стабилизацией.
4. Поднимать в SLA только то, что организация реально умеет поддерживать.
   Внешнее обязательство имеет смысл только тогда, когда есть процессы эскалации, измерения и компенсации.
5. Использовать эти сущности как инструмент управления.
   SLO влияет на rollout policy, alerting, release gating, incident response и capacity planning.

## Ключевые компоненты / параметры
- Определение индикатора:
  что именно измеряется и что считается успешным результатом.
- Окно измерения:
  минута, час, rolling 7 days, rolling 30 days.
- Популяция:
  все запросы, premium tenants, только write-actions, только user-visible sessions.
- Целевое значение:
  например `99.9%`, `p95 < 2s`, grounded citation rate выше `98%`.
- Error budget:
  допустимый объём ошибок или деградации.
- Scope обязательства:
  какие клиенты, регионы, тарифы и сценарии покрываются.

## Trade-offs
- Более жёсткий SLO улучшает стабильность, но уменьшает скорость изменений и увеличивает стоимость operations.
- Слишком много SLI создают шум и размывают ownership.
- Инфраструктурный SLI проще считать, но он может не отражать AI-specific failures.
- Quality-oriented SLI полезнее для AI, но их сложнее валидировать автоматически.
- Широкий SLA повышает доверие клиента, но увеличивает юридический и операционный риск.

## Как выбирать
Выбирать нужно те индикаторы, которые ближе всего к реальной пользовательской ценности.

- Для базового health нужны availability и latency SLI.
- Для AI-систем, где важна корректность, нужны quality SLI: grounded answer rate, citation accuracy, extraction accuracy.
- Для agentic systems важны workflow SLI: успешное выполнение действия, tool success rate, task completion rate.
- SLA нужно использовать ограниченно: только для тех показателей, которые команда умеет стабильно измерять, защищать и исправлять.

Практическое правило: начать с небольшого набора высокосигнальных SLI, построить на них реалистичные SLO и не превращать каждый внутренний SLO во внешний SLA.

## System design perspective
- Где это находится в архитектуре:
  В обсуждении reliability, observability, customer commitments и release policy.
- С чем взаимодействует:
  С [non-functional-requirements.md](./non-functional-requirements.md), [bottleneck-analysis.md](./bottleneck-analysis.md), [../08-observability/llm-metrics.md](../08-observability/llm-metrics.md) и [../08-observability/alerting.md](../08-observability/alerting.md).
- На какие решения влияет:
  На fallback strategy, multi-provider routing, alert thresholds, canary rollout, error budget policy и степень redundancy.

## Failure modes
- Что ломается:
  Команда измеряет не то, ставит нереалистичные цели или обещает SLA, который не может поддерживать операционно.
- Почему:
  Термины берутся из классического web reliability без адаптации под AI-specific failure modes: hallucinations, retrieval misses, tool misuse, degraded answer quality.
- Как детектить:
  Пользователи жалуются, хотя «uptime зелёный», алерты не помогают, SLO систематически нарушается или SLI не коррелируют с пользовательской болью.
- Как исправлять:
  Пересмотреть SLI с фокусом на user-visible outcomes, уменьшить их число, ввести error budget policy и жёстко разделить internal targets и external commitments.

## Частые ошибки
- Говорить `SLA`, когда имеется в виду `SLO`.
- Считать uptime единственной метрикой надёжности.
- Игнорировать quality и workflow success в AI-системах.
- Выбирать SLI, которые удобны инженерно, но не важны пользователю.
- Обещать жёсткий SLO без ресурсов, процессов и архитектуры, которые позволяют его держать.

## Метрики / как оценивать
- Availability SLI: successful request rate, timeout rate, dependency success rate.
- Latency SLI: `p95 response latency`, first-token latency, tool round-trip latency.
- Quality SLI: grounded answer rate, citation correctness, extraction accuracy, human review pass rate.
- Workflow SLI: completed task rate, tool success rate, recovery rate after fallback.
- SLO health: burn rate, remaining error budget, frequency of violations by tenant, region or feature.

## Вопросы на интервью
- В чём разница между SLI, SLO и SLA для production AI assistant?
- Почему uptime endpoint недостаточен как метрика надёжности generative AI system?
- Какие SLI ты бы выбрал для enterprise RAG assistant?
- Когда внутренний SLO имеет смысл превращать во внешний SLA?
- Как error budget должен влиять на rollout новых моделей и промптов?

## Связанные темы
- [non-functional-requirements.md](./non-functional-requirements.md)
- [bottleneck-analysis.md](./bottleneck-analysis.md)
- [../08-observability/llm-metrics.md](../08-observability/llm-metrics.md)
- [../08-observability/alerting.md](../08-observability/alerting.md)
- [../07-scalability-and-reliability/fallback-strategies.md](../07-scalability-and-reliability/fallback-strategies.md)

## TODO / Deep dive
- Наборы SLI для chat, RAG, extraction и agentic systems.
- Шаблоны error budget policy для AI platform teams.
- Принципы выбора quality-метрик, которые можно поднимать до уровня SLA.
