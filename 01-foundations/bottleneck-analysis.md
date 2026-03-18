# Анализ узких мест (Bottleneck Analysis)

## Что это
Анализ узких мест (Bottleneck Analysis) — это поиск этапа системы, который в данный момент ограничивает end-to-end performance, throughput, reliability или cost efficiency.

В AI-системах bottleneck редко сводится к одному серверу. Узким местом может быть retrieval, prompt assembly, tokenization, prefill, decode, давление на GPU memory, очередь на inference, fan-out по инструментам, rate limits внешних API или даже ручная модерация.

## Зачем это нужно
AI-система почти всегда представляет собой многоступенчатый пайплайн. Если оптимизировать не тот этап, можно потратить много времени и денег без заметного улучшения для пользователя.

На интервью это важный маркер зрелости. Ответ «модель работает медленно» обычно слишком поверхностный. Сильный кандидат показывает, где именно теряется время, capacity или reliability на критическом пути запроса.

## Как это работает
Анализ нужно вести по всему request path, а не по отдельным сервисам.

1. Нарисовать жизненный цикл запроса.
   Обычно он включает ingress, auth, prompt construction, retrieval, reranking, context packing, model prefill, token decode, tool calls, post-processing, storage и response streaming.
2. Разбить end-to-end latency по стадиям.
   Смотреть нужно не только на average latency, но и на `p95`, `p99`, first-token latency и full completion time.
3. Проверить насыщение ресурсов.
   Это CPU, GPU, memory, network, disk I/O, queue depth, database load, provider-side limits.
4. Разделить service time и wait time.
   Компонент может работать быстро сам по себе, но быть bottleneck из-за очереди, scheduler contention или общего dependency saturation.
5. Найти доминирующее ограничение.
   Нужно понять, улучшение какого этапа сильнее всего улучшит важную метрику: latency, throughput, quality или cost.
6. Исправлять по одному bottleneck за раз.
   После оптимизации bottleneck почти всегда смещается, поэтому измерение нужно повторять.

Для AI-пайплайна полезно делить bottleneck на три класса:

- Compute bottleneck:
  prefill, decode, embedding generation, reranking, OCR, document parsing.
- Data bottleneck:
  медленный retrieval, stale index, oversized context, storage contention, cache miss.
- Control-flow bottleneck:
  queueing, orchestration overhead, retries, serial tool execution, human approval, external rate limiting.

## Ключевые компоненты / параметры
- Stage-level latency по всему пути запроса.
- Tail latency: `p95`, `p99`, first-token latency, time-to-last-token.
- Throughput: requests per second, jobs per minute, tokens per second.
- Queue depth и queue wait time.
- CPU, GPU, memory, network, storage utilization.
- Batch size, batch wait time и batching efficiency.
- Context length, retrieval fan-out, tool fan-out, retry volume.
- Failure rate по стадиям: timeout, parse error, retrieval miss, tool error, rate limit.
- Cost per stage и total cost per successful task.

## Trade-offs
- Более глубокая instrumentation улучшает диагностику, но увеличивает overhead и объём telemetry.
- Batching повышает throughput, но может ухудшить tail latency.
- Увеличение context window может улучшить quality, но повышает prefill cost и latency.
- Более глубокий retrieval и reranking повышают relevance, но замедляют critical path.
- Caching снижает latency и cost, но может ухудшить freshness и correctness.
- Параллельный запуск tool calls уменьшает latency, но увеличивает cost и failure fan-out.

## Как выбирать
Искать bottleneck нужно относительно метрики, которая важнее всего для системы.

- Для interactive assistants сначала оптимизировать latency bottleneck.
- Для batch inference и массовой генерации сначала оптимизировать throughput и cost bottleneck.
- Для нестабильной production-системы сначала оптимизировать reliability bottleneck: retries, queue collapse, dependency failures.
- Для систем, где ответы быстрые, но плохие, искать quality bottleneck: retrieval quality, context packing, ranking, prompt design.

Второй критерий — leverage:

- Сначала исправлять bottleneck на critical path.
- Сначала исправлять bottleneck, затрагивающий большую часть трафика.
- Сначала исправлять структурные проблемы, а не micro-optimizations.

## System design perspective
- Где это находится в архитектуре:
  В performance tuning, incident analysis, capacity planning, cost optimization и scale discussions.
- С чем взаимодействует:
  С [non-functional-requirements.md](./non-functional-requirements.md), [sla-slo-sli-basics.md](./sla-slo-sli-basics.md), [../02-llm-systems/prefill-vs-decode.md](../02-llm-systems/prefill-vs-decode.md), [../07-scalability-and-reliability/queues-and-backpressure.md](../07-scalability-and-reliability/queues-and-backpressure.md), [../08-observability/tracing.md](../08-observability/tracing.md).
- На какие решения влияет:
  На caching, batching, autoscaling, retrieval depth, model choice, provider routing, queue design, parallelism и fallback strategy.

## Failure modes
- Что ломается:
  Команда оптимизирует модель, хотя bottleneck находится в retrieval или orchestration; улучшает `p50`, но не трогает `p99`; переносит bottleneck в другой слой.
- Почему:
  Нет хорошей end-to-end telemetry, анализ смотрит на средние значения, игнорируются очереди и shared dependencies.
- Как детектить:
  Пользовательская latency почти не улучшается после оптимизации, trace spans показывают доминирующий этап, ресурсы одного слоя постоянно на saturation, retries усиливают нагрузку.
- Как исправлять:
  Ввести distributed tracing, stage-level metrics, load testing, saturation dashboards и повторную проверку после каждого изменения.

## Частые ошибки
- Считать, что bottleneck всегда находится в `LLM`.
- Смотреть только на average latency.
- Не различать first-token latency и total completion latency.
- Игнорировать queueing delay, autoscaling lag и provider rate limits.
- Разбирать отдельный сервис вместо всего user-visible path.
- Оптимизировать cost так, что падают throughput или quality.

## Метрики / как оценивать
- `p50`, `p95`, `p99` по стадиям.
- Queue depth, queue wait time, dropped work.
- Saturation ресурсов: CPU, GPU, memory, network, storage.
- Throughput до и после изменений.
- GPU utilization и batching efficiency.
- Retrieval hit rate, reranker latency, context size, tool success rate.
- Cost per stage и total cost per successful task.

## Вопросы на интервью
- Как найти bottleneck в медленной enterprise RAG system?
- Почему retrieval или prompt assembly могут быть bottleneck даже при большой модели?
- В чём разница между throughput bottleneck и tail-latency bottleneck?
- Как понять, что batching помогает throughput, но вредит интерактивности?
- Почему после исправления одного bottleneck почти всегда появляется следующий?

## Связанные темы
- [non-functional-requirements.md](./non-functional-requirements.md)
- [sla-slo-sli-basics.md](./sla-slo-sli-basics.md)
- [../02-llm-systems/prefill-vs-decode.md](../02-llm-systems/prefill-vs-decode.md)
- [../07-scalability-and-reliability/queues-and-backpressure.md](../07-scalability-and-reliability/queues-and-backpressure.md)
- [../08-observability/tracing.md](../08-observability/tracing.md)

## TODO / Deep dive
- Типовые bottleneck-паттерны для chat systems, RAG, agents и batch inference.
- Простые идеи из queueing theory, полезные для интервью.
- Сквозной кейс, где bottleneck смещается после batching, caching или model routing.
