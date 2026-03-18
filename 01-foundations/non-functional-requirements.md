# Нефункциональные требования (Non-Functional Requirements)

## Что это
Нефункциональные требования (Non-Functional Requirements, NFRs) описывают не то, что система делает, а то, как она должна работать. Для AI-систем это обычно включает задержку (latency), пропускную способность (throughput), доступность (availability), стоимость (cost), масштабируемость (scalability), безопасность (security) и качество (quality).

В AI-архитектуре именно NFRs часто сильнее влияют на решение, чем функциональные требования. Две системы могут одинаково «отвечать на вопросы пользователя», но если одна должна укладываться в `p95 < 2s`, а другая может работать асинхронно на чувствительных данных, то архитектуры будут принципиально разными.

## Зачем это нужно
Большинство production-проблем AI-систем связано не с отсутствием модели, а с нарушением эксплуатационных ограничений:

- ответ слишком медленный для интерактивного интерфейса;
- throughput падает на пиках нагрузки;
- стоимость запроса слишком высока;
- доступность зависит от одного model provider;
- требования по security и privacy несовместимы с выбранным data flow;
- качество деградирует под нагрузкой, при смене промпта или модели.

На интервью NFRs показывают зрелость мышления: кандидат не просто описывает компоненты, а объясняет, почему выбрал именно такие trade-offs.

## Как это работает
С NFRs нужно работать не как с чеклистом, а как с ранжированным набором ограничений.

1. Определить доминирующие измерения.
   Нужно понять, что для системы критичнее: latency, quality, cost, availability, security или scalability.
2. Перевести общие слова в целевые значения.
   Не «должно быть быстро», а `p95 latency < 2s`; не «должно быть надёжно», а конкретный success rate или error budget.
3. Разделить жёсткие ограничения и желательные улучшения.
   Требование по compliance обычно нельзя нарушить, а улучшение `p95` с 2.0s до 1.7s может быть вторичным.
4. Связать каждый NFR с архитектурными решениями.
   Latency влияет на размер модели, caching и глубину retrieval. Cost влияет на routing и batching. Availability влияет на failover и fallback.
5. Определить порядок жертв при конфликте ограничений.
   Нужно заранее понимать, что система ухудшит первым: полноту ответа, свежесть контекста, latency или качество reasoning.
6. Настроить observability.
   Если NFR не измеряется в production, он не управляет архитектурой.

## Ключевые компоненты / параметры
- Latency:
  end-to-end response time, `p50`, `p95`, `p99`, first-token latency, time-to-completion.
- Throughput:
  requests per second, tokens per second, concurrency, queue depth, batch size.
- Availability:
  success rate, timeout rate, failover readiness, graceful degradation.
- Cost:
  cost per request, cost per successful task, GPU utilization, token spend, retrieval cost.
- Scalability:
  horizontal scaling, autoscaling lag, tenant isolation, capacity headroom, regional expansion.
- Security:
  authentication, authorization, data isolation, prompt injection resistance, auditability, secrets handling.
- Quality:
  accuracy, groundedness, hallucination rate, retrieval precision, citation correctness, human acceptance.

## Trade-offs
- Меньшая latency часто требует меньшей модели, меньшего контекста или более агрессивного caching.
- Более высокий throughput часто достигается batching, но batching может ухудшить tail latency.
- Более высокая availability требует redundancy, multi-provider routing и усложняет operations.
- Более сильные security controls ограничивают caching, observability и использование внешних API.
- Более высокое качество обычно увеличивает compute cost, длину контекста и сложность пайплайна.
- Слишком агрессивная оптимизация cost может незаметно разрушить quality или reliability.

## Как выбирать
Выбирать приоритет NFRs нужно от ценности продукта, уровня риска и экономики системы.

- Latency важнее всего для user-facing assistant, voice systems и interactive copilots.
- Quality и groundedness важнее для enterprise retrieval-augmented generation (Retrieval-Augmented Generation, RAG), decision support и high-trust domains.
- Cost важнее для high-volume consumer systems и внутренних платформ с массовым использованием.
- Availability важнее для критичных бизнес-процессов и platform products.
- Security и auditability важнее для regulated data и систем, которые выполняют действия.
- Scalability важнее при bursty traffic, глобальном трафике и multi-tenant deployment.

Нельзя честно поставить все NFRs на первое место. В хорошем дизайне всегда есть primary objective и понятные вторичные компромиссы.

## System design perspective
- Где это находится в архитектуре:
  После уточнения функционального scope и до выбора serving strategy, storage, queueing и reliability patterns.
- С чем взаимодействует:
  С [requirements-clarification.md](./requirements-clarification.md), [sla-slo-sli-basics.md](./sla-slo-sli-basics.md), [bottleneck-analysis.md](./bottleneck-analysis.md), а также с разделом [../07-scalability-and-reliability/README.md](../07-scalability-and-reliability/README.md).
- На какие решения влияет:
  На model routing, retrieval depth, caching, batching, autoscaling, fallback strategy, multi-region deployment, data retention и guardrails.

## Failure modes
- Что ломается:
  Система работает в демо, но оказывается слишком медленной, дорогой, недоступной, небезопасной или нестабильной по качеству.
- Почему:
  Команда проектирует только функциональность и поздно вспоминает про эксплуатационные ограничения, либо не приоритизирует их.
- Как детектить:
  Повторяющиеся инциденты по tail latency, timeout rate, cloud spend, policy violations, poor adoption, quality regressions under load.
- Как исправлять:
  Зафиксировать измеримые цели заранее, связать их с архитектурой, построить метрики и внедрить degradation/fallback policy при нарушении целевых показателей.

## Частые ошибки
- Перечислять NFRs без приоритизации.
- Считать uptime единственной метрикой надёжности AI-системы.
- Игнорировать quality как эксплуатационную характеристику.
- Вспоминать о cost только после выбора модели.
- Рассматривать scalability только как рост числа запросов, а не токенов, длины контекста и fan-out по инструментам.
- Сводить security только к auth, игнорируя data leakage и prompt injection.

## Метрики / как оценивать
- Latency: `p50`, `p95`, `p99`, first-token latency, time-to-completion.
- Throughput: requests per second, tokens per second, queue wait time.
- Availability: successful task rate, timeout rate, dependency failure rate.
- Cost: cost per request, cost per resolved task, cost by model tier, GPU utilization.
- Scalability: saturation point, autoscaling recovery time, utilization headroom.
- Security: policy violation rate, access control failures, prompt injection success rate.
- Quality: grounded answer rate, task success rate, citation accuracy, human review pass rate.

## Вопросы на интервью
- Какое нефункциональное требование сильнее всего меняет архитектуру enterprise RAG assistant?
- Как балансировать latency и quality в user-facing copilot?
- Почему cost является первоклассным ограничением в AI-системах?
- Что меняется в архитектуре, если система работает только на sensitive internal data?
- Как рассуждать о scalability в token-heavy AI system, а не в обычном web API?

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
