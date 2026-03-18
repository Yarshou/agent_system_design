# Нефункциональные требования (Non-Functional Requirements)

## Что это
Нефункциональные требования (Non-Functional Requirements, NFRs) описывают не то, что система делает, а то, как она должна работать под реальной нагрузкой, при реальных отказах и в реальной экономике. Для AI-систем это в первую очередь задержка (latency), пропускная способность (throughput), доступность (availability), стоимость (cost), масштабируемость (scalability), безопасность (security) и качество (quality).

В AI-архитектуре именно NFRs чаще всего определяют архитектуру сильнее, чем функциональные требования. Две системы могут одинаково "отвечать на вопросы пользователя", но если одна обязана укладываться в `p95 < 2s`, а другая работает асинхронно с чувствительными данными и обязана давать трассируемые ответы, то это уже две разные архитектуры, две разные economics-модели и два разных operational envelope.

## Зачем это нужно
Большинство production-проблем AI-систем связано не с отсутствием модели, а с тем, что система не выдерживает эксплуатационные ограничения:

- ответ слишком медленный для интерактивного интерфейса;
- throughput рушится на пиках нагрузки;
- стоимость запроса съедает unit economics;
- доступность зависит от одного model provider или одного retrieval-path;
- требования по security и privacy несовместимы с выбранным data flow;
- качество деградирует под нагрузкой, после смены модели или из-за drift в retrieval;
- система проходит демо, но не выдерживает реальный traffic shape, multi-tenancy и failure patterns.

На интервью NFRs показывают зрелость мышления: кандидат не перечисляет абстрактные свойства системы, а говорит, какие ограничения доминируют, как они измеряются, чем за них платят и что система пожертвует первой.

## Как это работает
С NFRs работают не как с чеклистом, а как с системой ограничений, которая принуждает архитектуру к конкретным решениям.

1. Определить доминирующие измерения.
   Зафиксировать, что для системы первично: latency, quality, cost, availability, security или scalability. Без этого любой design discussion превращается в перечисление технологий.
2. Перевести общие слова в целевые значения.
   Формулировка уровня "быстро" бесполезна. Рабочая формулировка выглядит так: `p95 latency < 2s`, `timeout rate < 0.5%`, `cost per successful task <$0.03`, `grounded answer rate > 90%`.
3. Разделить жёсткие ограничения и желательные улучшения.
   Compliance, data residency и policy enforcement не торгуются. Улучшение `p95` с 2.0s до 1.7s торгуется.
4. Связать каждый NFR с архитектурными решениями.
   Latency меняет размер модели, глубину retrieval и стратегию caching. Cost меняет routing, batching и token budget. Availability меняет failover, fallback и dependency isolation.
5. Явно определить, чем система платит при конфликте ограничений.
   Архитектура без зафиксированного порядка жертв разваливается в первом же инциденте. Нужно заранее решить, что ухудшается первым: полнота ответа, freshness контекста, accuracy, latency или coverage.
6. Настроить observability.
   NFR, который не измеряется в production, не управляет архитектурой. Он существует только в документации.

## Ключевые компоненты / параметры
- Latency:
  end-to-end response time, `p50`, `p95`, `p99`, first-token latency, time-to-completion, queue wait time.
- Throughput:
  requests per second, tokens per second, concurrency, queue depth, batch size, prefill/decode utilization.
- Availability:
  success rate, timeout rate, provider error rate, failover readiness, degraded success rate.
- Cost:
  cost per request, cost per successful task, GPU utilization, token spend, retrieval cost, idle capacity cost.
- Scalability:
  horizontal scaling, autoscaling lag, tenant isolation, capacity headroom, hotspot resilience, regional expansion.
- Security:
  authentication, authorization, data isolation, prompt injection resistance, auditability, secrets handling, policy enforcement.
- Quality:
  accuracy, groundedness, hallucination rate, retrieval precision, citation correctness, task completion rate, human acceptance.

## Trade-offs
- Увеличение context size -> улучшает grounding и снижает риск пропуска релевантного факта -> увеличивает prefill latency -> повышает pressure на GPU memory -> снижает throughput и делает tail latency менее предсказуемой.
- Использование более крупной модели -> повышает reasoning quality и устойчивость на сложных запросах -> увеличивает latency на token generation -> повышает cost per request -> сокращает capacity headroom на тех же ресурсах.
- Более агрессивный caching -> снижает median latency и cost -> повышает риск stale responses и cache inconsistency -> усложняет invalidation и может маскировать деградацию основного pipeline.
- Более глубокий retrieval pipeline с query rewriting, multi-stage retrieval и reranking -> улучшает recall и citation quality -> добавляет сетевые hop'ы и CPU/GPU work -> ухудшает p95/p99 и повышает blast radius при отказе зависимостей.
- Batching на inference -> повышает throughput и utilization -> добавляет queueing delay -> раздувает p99 latency при bursty traffic -> делает interactive workloads нестабильными.
- Multi-provider routing -> повышает availability и снижает vendor concentration risk -> усложняет evaluation, prompt compatibility и observability -> увеличивает operational complexity и число failure modes.
- Жёсткие security controls и data isolation -> снижают риск leakage и compliance violations -> ограничивают shared caching, cross-tenant optimization и внешние integrations -> повышают cost и усложняют performance tuning.
- Агрессивное снижение token budget -> режет cost и latency -> ухудшает answer completeness и robustness -> повышает вероятность silent quality regression, которую долго не замечают без offline eval и review loops.

## Decision heuristics (NFR-driven design)
Это главный раздел. Здесь NFRs превращаются в правила выбора архитектуры.

- Если primary constraint = latency:
  выбирать меньшую модель или routing на дешёвую fast-path модель для большинства запросов; ограничивать context length; использовать aggressive caching; избегать глубоких retrieval pipelines; выносить enrichment и post-processing из sync path; резать tool fan-out.
- Если primary constraint = latency в voice или copilot scenario:
  оптимизировать first-token latency, а не только full completion time; держать retrieval в одном hop; заранее прогревать model workers; отказываться от reranking в sync path, если он не даёт измеримого прироста качества.
- Если primary constraint = quality:
  увеличивать context budget только до точки, где рост groundedness подтверждается eval'ами; добавлять reranking; использовать более сильную модель на hard-path; принимать более высокую latency и cost; усиливать citation и validation steps.
- Если quality критична в regulated или high-trust domain:
  строить architecture вокруг traceability, deterministic retrieval boundaries и explicit citations; лучше вернуть "insufficient evidence", чем сгенерировать правдоподобную ложь.
- Если primary constraint = cost:
  снижать model size; вводить model tiering; оптимизировать batching для async workloads; сокращать token usage через summarization и retrieval pruning; вводить hard budgets на context и output length; кэшировать expensive intermediate results.
- Если cost ограничен, но quality нельзя резко ухудшить:
  использовать cheap-first routing с escalation на дорогую модель только для сложных запросов; сначала оптимизировать retrieval waste и output verbosity, а не слепо ухудшать модель.
- Если primary constraint = throughput или high-scale:
  проектировать систему под batching, queueing и autoscaling; измерять tokens per second, а не только requests per second; изолировать noisy tenants; снижать per-request work; считать fan-out как multiplicative load, а не как "ещё один сервисный вызов".
- Если primary constraint = availability:
  убирать single points of failure в provider layer, vector store и orchestration path; проектировать fallback modes; поддерживать degraded mode с урезанным quality profile; жертвовать richness ответа раньше, чем success rate.
- Если primary constraint = security:
  запрещать неявные data flows; разделять tenants на уровне storage, cache и logs; минимизировать retention; отключать внешние tools по умолчанию; считать prompt injection не edge case, а стандартной враждебной нагрузкой.
- Если primary constraint = scalability при глобальном трафике:
  закладывать regional capacity, replication lag, quota fragmentation по регионам и более сложный failover; проблема перестаёт быть только про autoscaling и становится проблемой supply planning.

Хороший design начинается не с "какие компоненты возьмём", а с "какое ограничение нельзя нарушить". После этого выбор компонентов становится почти механическим.

## NFR conflicts and priority resolution
Конфликты между NFRs неизбежны. Senior/staff-level решение заключается не в том, чтобы "сбалансировать всё", а в том, чтобы явно назвать, что сломается и чем система заплатит.

- Latency vs quality:
  если увеличивать retrieval depth, context и model size, quality растёт, но p95/p99 уезжают вверх. Первым обычно жертвуют answer richness, depth of reasoning или число citations в sync path. Senior engineers оставляют fast-path для большинства запросов и отдельный slow-path для сложных кейсов вместо того, чтобы делать весь трафик дорогим и медленным.
- Cost vs quality:
  если резать model tier, context и reranking без guardrails, качество сначала деградирует незаметно, а потом падает business outcome. Первым жертвуют redundancy и overly verbose outputs, затем retrieval waste, и только потом model quality. Сильные инженеры режут не "качество вообще", а конкретные источники неэффективности: лишние токены, пустой retrieval, бесполезные tool calls.
- Availability vs cost:
  multi-region, warm standby и multi-provider routing резко повышают устойчивость, но увеличивают idle cost и operational complexity. Первым жертвуют richness degraded mode, а не failover capacity для критичного трафика. Senior engineers различают required availability для core workflow и "nice-to-have" resilience для вторичных функций.
- Security vs latency:
  inline policy checks, PII scrubbing и tool authorization добавляют latency, но их removal создаёт несоразмерный risk surface. Первым жертвуют convenience и часть caching efficiency, а не контроль данных. Сильные кандидаты явно говорят, что security constraints доминируют над UX optimization в sensitive workflows.
- Throughput vs fairness:
  агрессивный batching и shared queues поднимают utilization, но создают head-of-line blocking и tenant interference. Senior engineers вводят traffic classes, quota isolation и admission control вместо одного "эффективного" общего queue.

## Как выбирать
Выбор приоритета NFRs идёт от ценности продукта, риска ошибки и economics системы.

- Latency доминирует в user-facing assistant, voice systems и interactive copilots, где пользователь прекращает взаимодействие быстрее, чем система заканчивает reasoning.
- Quality и groundedness доминируют в enterprise RAG, decision support и high-trust workflows, где правдоподобная ошибка стоит дороже медленного ответа.
- Cost доминирует в high-volume consumer systems и внутренних AI platforms, где плохая unit economics убивает продукт даже при хорошем user experience.
- Availability доминирует в системах, встроенных в критичный бизнес-процесс, где отказ AI-пайплайна блокирует операцию целиком.
- Security и auditability доминируют в regulated data, internal enterprise systems и agentic workflows, где модель получает доступ к данным или действиям.
- Scalability доминирует при bursty traffic, глобальном трафике, multi-tenant deployment и большом fan-out по инструментам и retrieval steps.

Нельзя честно поставить все NFRs на первое место. В хорошем дизайне всегда есть primary objective, explicit second-order constraints и понятный sacrifice order.

## Production reality
В production NFRs ломаются не на абстрактном уровне, а на конкретных физических и организационных ограничениях.

- GPU memory limits:
  длинный context, большой batch и крупная модель конкурируют за одну и ту же память. Итог: OOM, smaller effective batch, fallback на менее эффективную конфигурацию, рост latency и падение throughput.
- Token explosion:
  длинный system prompt, большой retrieved context, chain-of-thought style prompting, tool traces и verbose outputs превращают один запрос в кратно более дорогой workload. Итог: cost spike, prefill latency spike, saturation GPU/provider quotas.
- Provider rate limits:
  система проходит локальные тесты, а затем упирается в tokens-per-minute или requests-per-minute limits. Итог: 429s, retries, queue growth, cascading latency explosion.
- Autoscaling lag:
  burst traffic приходит быстрее, чем поднимаются новые workers или GPU capacity. Итог: queue depth растёт, p99 улетает, часть пользователей попадает в timeouts ещё до того, как autoscaling успевает помочь.
- Cold start penalties:
  serverless or elastic inference выглядит экономно, пока не появляется spiky traffic. Итог: первый запрос после scale-out или idle периода получает секунды дополнительной задержки.
- Cost spikes under load:
  при деградации cache hit rate или росте complex queries система начинает слать больше токенов в более дорогую модель. Итог: нагрузка растёт, а вместе с ней растёт и cost per successful task; margin рушится быстрее, чем заметен рост traffic.
- Hidden bottlenecks in retrieval:
  bottleneck часто не в модели, а в vector DB, reranker, metadata filters или network hop between services. Итог: команда оптимизирует inference, а p95 не меняется.
- Multi-tenant interference:
  один крупный tenant или batch-heavy workload выдавливает interactive traffic. Итог: формально capacity есть, но user-facing latency становится неприемлемой.
- Human process constraints:
  model upgrades, prompt changes и retrieval schema changes проходят без полноценного eval gate. Итог: quality regression появляется в production раньше, чем в monitoring.

## System design impact (very concrete)
- Latency:
  меняет model choice, max context length, sync/async split, retrieval depth, cache placement, precomputation strategy, число external calls в request path.
- Throughput:
  меняет batching strategy, queue design, concurrency control, worker model, admission control, tenant isolation и backpressure patterns.
- Availability:
  меняет provider strategy, fallback design, retries, timeout budgets, circuit breakers, regional topology, degradation policy.
- Cost:
  меняет model routing, token budget, caching layers, async processing, summarization strategy, reserved capacity vs on-demand, eval policy для expensive paths.
- Scalability:
  меняет shard strategy, autoscaling signals, queue partitioning, multi-region rollout, quota management, noisy-neighbor isolation.
- Security:
  меняет storage boundaries, logging policy, cache sharing, tool permissions, secret management, data residency architecture, audit trail requirements.
- Quality:
  меняет retrieval depth, reranking, model tier, validation layers, citation enforcement, human review insertion points, rollback policy для model/prompt changes.

Если кандидат говорит "latency влияет на выбор модели", этого мало. Staff-level ответ звучит так: "Из-за `p95 < 2s` я ограничу context до фиксированного budget, уберу synchronous reranking, добавлю semantic cache для repeated queries и оставлю escalation path на более сильную модель только для hard queries".

## System design perspective
- Где это находится в архитектуре:
  После уточнения функционального scope и до выбора serving strategy, storage, queueing, reliability patterns и deployment topology.
- С чем взаимодействует:
  С [requirements-clarification.md](./requirements-clarification.md), [sla-slo-sli-basics.md](./sla-slo-sli-basics.md), [bottleneck-analysis.md](./bottleneck-analysis.md), а также с разделом [../07-scalability-and-reliability/README.md](../07-scalability-and-reliability/README.md).
- На какие решения влияет:
  На model routing, retrieval depth, caching, batching, autoscaling, fallback strategy, multi-region deployment, data retention, quota management и guardrails.

## Failure modes
- `p99 latency explodes`:
  ломается интерактивный UX, пользователи видят спиннеры и timeouts, success rate падает даже без полного outage.
  почему: batching + queueing + autoscaling lag + длинный context одновременно раздувают tail latency.
  как проявляется в метриках: растут `p95/p99`, queue depth, time-to-first-token, timeout rate; utilization держится на плато; error rate может оставаться умеренной до последнего.
  как исправлять: урезать context budget, разделить interactive и batch traffic, ограничить batch size, ввести admission control, держать warm capacity, упростить sync path.
- `cost per request spikes`:
  ломается unit economics, бюджет выгорает непропорционально росту трафика.
  почему: падает cache hit rate, растёт средняя длина prompt/completion, routing чаще выбирает дорогую модель, retrieval приносит лишний контекст.
  как проявляется в метриках: растут input/output tokens per request, cost by model tier, cost per successful task, GPU hours without proportional business gain.
  как исправлять: жёстко лимитировать token budget, pruning retrieval context, внедрить cheap-first routing, кэшировать дорогие intermediate results, отключить low-value verbosity.
- `quality collapses under load`:
  ломается trust, пользователи получают формально быстрые, но фактически бесполезные ответы.
  почему: система упрощает pipeline под давлением latency/cost, retrieval timeout'ится, fallback модель хуже, а degraded mode не контролируется eval'ами.
  как проявляется в метриках: растут fallback rate, retrieval miss rate, human rejection rate, citation errors; latency при этом может даже улучшиться.
  как исправлять: разделить quality-preserving и latency-preserving degradation modes, измерять quality отдельно от uptime, добавить eval gates на fallback paths.
- `provider dependency outage`:
  ломается inference path или retrieval path, часть трафика полностью теряет работоспособность.
  почему: single provider, несовместимые prompts между провайдерами, неподготовленный failover, отсутствие warm credentials/quotas на secondary path.
  как проявляется в метриках: резкий рост provider-specific errors, timeout rate, circuit breaker opens, резкое переключение traffic на fallback.
  как исправлять: поддерживать multi-provider readiness, регулярно тестировать failover, держать совместимые prompt contracts, изолировать provider-specific adapters.
- `vector store becomes bottleneck`:
  ломается retrieval latency и groundedness, хотя inference capacity ещё есть.
  почему: metadata filtering, hot partitions, индекс не успевает за ingestion, запросы стали длиннее и сложнее.
  как проявляется в метриках: retrieval latency растёт быстрее model latency, cache miss rate растёт, recall падает, end-to-end latency уезжает без роста model utilization.
  как исправлять: пересмотреть shard strategy, сократить retrieval fan-out, оптимизировать filters, добавить caching на retrieval layer, разделить hot/cold corpora.
- `multi-tenant noisy neighbor`:
  ломается predictability, один tenant ухудшает SLA для остальных.
  почему: общий queue, общий batcher, отсутствие quotas и priority classes.
  как проявляется в метриках: SLA violations концентрируются по времени пиков одного tenant, queue wait time скачет, utilization высокий, но распределение latency нестабильно.
  как исправлять: ввести tenant isolation, rate limits, weighted fair queueing, отдельные pools для interactive и bulk traffic.

## Частые ошибки
- Перечислять NFRs без приоритизации и без численных целей.
- Считать uptime единственной метрикой надёжности AI-системы, игнорируя degraded quality и timeout-heavy failures.
- Игнорировать quality как эксплуатационную характеристику и не мерить её отдельно от latency.
- Начинать с выбора модели, не зафиксировав latency budget, token budget и cost envelope.
- Рассматривать scalability только как рост числа запросов, а не рост токенов, длины контекста, batch pressure и fan-out по инструментам.
- Сводить security к auth, игнорируя prompt injection, data leakage через logs/cache и cross-tenant contamination.
- Обсуждать fallback как "переключимся на другой сервис", не проверив quotas, prompt compatibility и degraded behavior.

## Метрики / как оценивать
- Latency: `p50`, `p95`, `p99`, first-token latency, time-to-completion, queue wait time.
- Throughput: requests per second, tokens per second, queue depth, batch efficiency, concurrency saturation.
- Availability: successful task rate, timeout rate, dependency failure rate, degraded success rate, failover success rate.
- Cost: cost per request, cost per resolved task, cost by model tier, tokens per request, GPU utilization, idle capacity cost.
- Scalability: saturation point, autoscaling recovery time, utilization headroom, per-tenant fairness, hotspot behavior.
- Security: policy violation rate, access control failures, prompt injection success rate, data exposure incidents, audit completeness.
- Quality: grounded answer rate, task success rate, citation accuracy, retrieval precision/recall, human review pass rate, fallback quality delta.

## Вопросы на интервью
- Какое нефункциональное требование сильнее всего меняет архитектуру enterprise RAG assistant и почему?
- Как вы зафиксируете sacrifice order между latency, quality и cost в user-facing copilot?
- Почему cost является first-class constraint в AI-системах, а не post-facto optimization?
- Что меняется в архитектуре, если система работает только на sensitive internal data и должна проходить audit?
- Как рассуждать о scalability в token-heavy AI system, а не в обычном web API?
- Что именно вы упростите первым, если `p99` выходит за SLO под burst traffic?

## How to stand out in interview (NFR section)
- Weak candidate:
  говорит "нужны latency, scalability, availability" и не переводит это в числа, архитектурные решения и explicit trade-offs.
- Strong candidate:
  формулирует конкретные SLO и budgets: `p95 < 2s`, `cost per successful task`, target quality metric, provider failure assumptions; объясняет, как эти числа меняют model choice, retrieval depth, batching и fallback.
- Senior/staff signal:
  кандидат говорит не только "что строить", но и "что сломается первым", "какие метрики это покажут", "чем система пожертвует", "какая деградация допустима", "какие ограничения задаёт экономика и operations".
- Weak candidate:
  пытается одновременно максимизировать latency, quality, availability и минимизировать cost без explicit prioritization.
- Strong candidate:
  прямо говорит: "Для этой системы quality важнее latency, поэтому я принимаю `p95` выше, добавляю reranking и citation validation, а для простых запросов оставляю cheap fast-path".
- Senior/staff signal:
  кандидат рассуждает через failure modes, blast radius, hidden bottlenecks, tenant isolation, provider quotas, autoscaling lag и degraded mode, а не только через happy path.

## Связанные темы
- [requirements-clarification.md](./requirements-clarification.md)
- [sla-slo-sli-basics.md](./sla-slo-sli-basics.md)
- [bottleneck-analysis.md](./bottleneck-analysis.md)
- [../07-scalability-and-reliability/fallback-strategies.md](../07-scalability-and-reliability/fallback-strategies.md)
- [../08-observability/cost-monitoring.md](../08-observability/cost-monitoring.md)

## TODO / Deep dive
- Шаблоны NFRs для разных типов AI-продуктов.
- Матрицы принятия решений cost-quality-latency.
- Security-паттерны для RAG, agents и multi-tenant AI platforms.
