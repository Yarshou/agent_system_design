# Анализ узких мест (Bottleneck Analysis)

## Что это
Анализ узких мест (Bottleneck Analysis) — это поиск этапа системы, который прямо сейчас ограничивает end-to-end performance, throughput, reliability или cost efficiency.

В AI-системах bottleneck редко сводится к одному серверу. Узким местом становится retrieval, prompt assembly, tokenization, prefill, decode, давление на GPU memory, очередь на inference, fan-out по инструментам, rate limits внешних API или ручная модерация.

## Зачем это нужно
AI-система почти всегда представляет собой многоступенчатый пайплайн. Оптимизация не того этапа сжигает инженерное время, увеличивает cost и не меняет пользовательский опыт.

На интервью это маркер зрелости. Ответ «модель работает медленно» звучит поверхностно. Сильный кандидат показывает, где именно теряются latency, capacity или reliability на critical path запроса, и связывает это с архитектурным решением.

## Как это работает
Анализ ведут по всему request path, а не по отдельным сервисам.

1. Нарисовать жизненный цикл запроса.
   Обычно он включает ingress, auth, prompt construction, retrieval, reranking, context packing, model prefill, token decode, tool calls, post-processing, storage и response streaming.
2. Разбить end-to-end latency по стадиям.
   Смотреть надо не только на average latency, а на `p95`, `p99`, first-token latency и full completion time.
3. Проверить насыщение ресурсов.
   Это CPU, GPU, memory, network, disk I/O, queue depth, database load, provider-side limits.
4. Разделить service time и wait time.
   Компонент часто работает быстро сам по себе, но становится bottleneck из-за очереди, scheduler contention или saturation общей dependency.
5. Найти доминирующее ограничение.
   Надо определить, улучшение какого этапа сильнее всего меняет целевую метрику: latency, throughput, quality или cost.
6. Исправлять по одному bottleneck за раз.
   После оптимизации bottleneck почти всегда смещается, поэтому измерение повторяют после каждого изменения.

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
- Более глубокая instrumentation добавляет spans, high-cardinality labels и storage write volume → telemetry overhead растёт → диагностика становится точнее, но часть latency и cost система создаёт сама себе.
- Aggressive batching повышает GPU occupancy и уменьшает cost per token → запросы ждут формирования batch → throughput растёт, а tail latency и интерактивность деградируют.
- Увеличение context window даёт модели больше сигнала → prefill занимает больше GPU time и memory bandwidth → quality локально улучшается, но concurrency падает и cost на успешный ответ растёт.
- Более глубокий retrieval и reranking увеличивают recall → critical path удлиняется из-за лишних remote calls и ranking compute → качество ответа растёт только если retrieval действительно был bottleneck, иначе система просто становится медленнее.
- Caching устраняет повторный compute и network I/O → freshness падает, а stale results накапливаются → latency и cost снижаются, но correctness и trust страдают.
- Параллельный запуск tool calls сокращает wall-clock latency → fan-out ошибок, rate-limit hits и cost растут пропорционально числу параллельных зависимостей → быстрые успешные запросы становятся быстрее, но failure blast radius расширяется.
- Более маленькая модель уменьшает decode latency и cost → reasoning headroom и answer robustness падают → система выдерживает больше трафика, но доля weak answers и fallback escalation растёт.
- Агрессивный autoscaling добавляет capacity быстрее → инфраструктура платит за пик заранее и дольше держит лишние инстансы → queue wait time падает, но unit economics ухудшается.

## Decision heuristics
- Если `first-token latency` плохой, а `tokens/sec` после старта нормальный → выбирай оптимизацию prefill, prompt assembly и retrieval, потому что bottleneck находится до первого токена, а не в decode.
- Если `p50` нормальный, а `p99` взлетает → выбирай queueing analysis, tail protection и backpressure, потому что проблему создают bursts, saturation и contention, а не средний compute.
- Если GPU utilization низкий, но latency высокий → выбирай анализ wait time, batch formation и upstream dependencies, потому что GPU простаивает, а запросы стоят в очередях или ждут данные.
- Если cost на запрос высокий при умеренной latency → выбирай model routing, context reduction и cache policy, потому что лишние токены и избыточный model tier сжигают бюджет быстрее, чем сама оркестрация.
- Если quality нестабильна, а latency приемлема → выбирай retrieval quality, ranking и context packing, потому что bottleneck находится в signal quality, а не в compute speed.
- Если retries растут быстрее трафика → выбирай rate-limit handling, idempotency и circuit breakers, потому что система усиливает нагрузку собственной реакцией на ошибки.
- Если throughput упирается в external API → выбирай queue isolation, concurrency caps и graceful degradation, потому что внешний provider задаёт верхнюю границу capacity.
- Если batch jobs проходят, а interactive traffic деградирует → разделяй очереди и capacity pools, потому что смешанный workload разрушает latency SLO у пользовательского трафика.
- Если один этап занимает меньше времени, чем следующий queue wait → оптимизируй очередь и admission control, потому что faster service time не помогает, когда доминирует ожидание.
- Если после оптимизации compute bottleneck метрики почти не изменились → пересматривай critical path целиком, потому что архитектурное ограничение находилось в другом слое.

## Как выбирать
Искать bottleneck надо относительно метрики, которая важнее всего для системы.

- Для interactive assistants сначала оптимизировать latency bottleneck.
- Для batch inference и массовой генерации сначала оптимизировать throughput и cost bottleneck.
- Для нестабильной production-системы сначала оптимизировать reliability bottleneck: retries, queue collapse, dependency failures.
- Для систем, где ответы быстрые, но плохие, искать quality bottleneck: retrieval quality, context packing, ranking, prompt design.

Второй критерий — leverage:

- Сначала исправлять bottleneck на critical path.
- Сначала исправлять bottleneck, затрагивающий большую часть трафика.
- Сначала исправлять структурные проблемы, а не micro-optimizations.
- Сначала исправлять ограничения, которые одновременно улучшают несколько метрик: latency, throughput и cost.

## Production reality
- Реальный bottleneck часто находится не в LLM, а в glue code вокруг неё: serialization, auth, feature flags, prompt hydration, vector DB hop, policy checks, audit logging.
- Shared infrastructure ломает локальные оптимизации. Один noisy neighbor на общей GPU pool или общей queue ухудшает `p99` для всех tenants, даже если средняя загрузка выглядит здоровой.
- Provider-side limits создают ложное ощущение достаточной capacity. Внутри кластера ресурсы свободны, но внешний API режет concurrency, и система упирается в 429/5xx раньше, чем в собственный compute.
- Autoscaling опаздывает на burst traffic. Пока новые workers или GPU-поды поднимаются, queue wait time растёт быстрее service time, и пользователи видят резкий скачок latency.
- Large context убивает scale не только через cost. Он снижает effective concurrency на GPU, увеличивает memory pressure и ухудшает batching efficiency.
- Retry storms добивают систему во время частичной деградации. Первичный сбой в dependency поднимает timeout rate, оркестратор делает retries, queue depth растёт, а деградация распространяется на здоровые сервисы.
- Tool fan-out ломает predictability. Один запрос агента может породить десятки sub-requests, и capacity planning по RPS без учёта tool expansion оказывается ложным.
- Human-in-the-loop этапы создают скрытый bottleneck. Формально pipeline автоматизирован, но SLA фактически определяется скоростью ручной проверки или policy approval.
- Multi-tenant workloads редко масштабируются линейно. Enterprise tenant с длинными документами и сложными tool chains съедает disproportionate share compute и взрывает tail latency.
- Observability часто запаздывает за архитектурой. Команда видит end-to-end latency, но не видит token-level decode stall, queue age, provider retry chain или saturation конкретного dependency.

Типовые production-сценарии отказа:

- После запуска нового retrieval policy quality слегка выросла, но `p95` удвоился, потому что fan-out по индексам и reranking удлинили critical path.
- После включения response caching cost снизился, но появились stale ответы, потому что invalidation отставал от обновления knowledge base.
- После aggressive batching throughput вырос на load test, но interactive users начали жаловаться на "медленный старт", потому что batch wait time съел first-token latency.
- После переключения на более дешёвую модель график cost улучшился, но support volume вырос, потому что качество reasoning упало на сложных запросах и выросла доля escalations.

## System design perspective
- Где это находится в архитектуре:
  В performance tuning, incident analysis, capacity planning, cost optimization и scale discussions.
- С чем взаимодействует:
  С [non-functional-requirements.md](./non-functional-requirements.md), [sla-slo-sli-basics.md](./sla-slo-sli-basics.md), [../02-llm-systems/prefill-vs-decode.md](../02-llm-systems/prefill-vs-decode.md), [../07-scalability-and-reliability/queues-and-backpressure.md](../07-scalability-and-reliability/queues-and-backpressure.md), [../08-observability/tracing.md](../08-observability/tracing.md).
- На какие решения влияет:
  На caching, batching, autoscaling, retrieval depth, model choice, provider routing, queue design, parallelism и fallback strategy.

## Failure modes
- Что ломается:
  Команда оптимизирует модель inference, хотя bottleneck находится в retrieval или orchestration.
  Почему:
  Локально дорогий компонент выглядит подозрительно, а end-to-end trace отсутствует или неполон.
  Как это проявляется в метриках:
  GPU time на запрос падает, но user-visible `p95` почти не меняется; доля времени в trace по-прежнему сидит в retrieval/tool stages.
  Как исправлять:
  Ввести distributed tracing по всему critical path, разрезать latency по стадиям и менять только этап, который доминирует в пользовательской метрике.

- Что ломается:
  Команда улучшает `p50`, а `p99` и SLO violation rate остаются плохими.
  Почему:
  Анализ опирается на средние значения и игнорирует queueing, burst traffic и shared-resource contention.
  Как это проявляется в метриках:
  Average latency падает, а `p99`, queue age и timeout rate остаются высокими; жалобы пользователей не исчезают.
  Как исправлять:
  Оптимизировать tail path: admission control, queue isolation, concurrency caps, warm pools, backpressure и деградацию неключевых функций.

- Что ломается:
  После локальной оптимизации bottleneck смещается, и система снова упирается в другой слой.
  Почему:
  В многоступенчатом pipeline throughput ограничивается самым медленным или самым перегруженным этапом прямо сейчас.
  Как это проявляется в метриках:
  После ускорения одного этапа растут queue wait time и utilization на соседнем; end-to-end gain оказывается меньше расчётного.
  Как исправлять:
  После каждого изменения повторять измерение, пересчитывать capacity модели и проверять следующий dominating stage.

- Что ломается:
  Retry policy превращает частичную деградацию dependency в полный incident.
  Почему:
  Retries без jitter, budget и circuit breaker мультиплицируют нагрузку на уже деградировавший сервис.
  Как это проявляется в метриках:
  Всплеск request volume без роста user traffic, рост 429/5xx, увеличение queue depth, saturation network/thread pools.
  Как исправлять:
  Ограничить retry budget, добавить exponential backoff с jitter, circuit breakers и fallback path с частичной деградацией.

- Что ломается:
  Batching улучшает throughput в benchmark, но ломает интерактивность продукта.
  Почему:
  Batch formation ждёт накопления запросов, а продукт чувствителен к first-token latency.
  Как это проявляется в метриках:
  GPU utilization и tokens/sec растут, но first-token latency, `p95` и abandonment rate ухудшаются.
  Как исправлять:
  Разделить interactive и batch traffic, ограничить batch wait window и оптимизировать отдельно throughput path и latency path.

- Что ломается:
  Large context strategy уменьшает hallucinations на части кейсов, но production capacity резко падает.
  Почему:
  Prefill начинает доминировать по GPU memory и compute, а effective concurrency падает.
  Как это проявляется в метриках:
  Растут prefill latency, memory pressure, OOM/restart frequency и cost per successful task; GPU utilization выглядит высоким, но throughput не растёт.
  Как исправлять:
  Сокращать context через better retrieval, summarization, chunk selection и tiered prompting вместо безусловного расширения window.

- Что ломается:
  External provider становится скрытым single point of failure.
  Почему:
  Вся критическая функциональность маршрутизируется через одного вендора без queue isolation и fallback.
  Как это проявляется в метриках:
  Пики 429/5xx коррелируют с ростом latency, error budget burn rate ускоряется, внутренняя инфраструктура при этом недогружена.
  Как исправлять:
  Добавить provider routing, per-provider concurrency caps, graceful degradation и fallback на более дешёвую или локальную модель для non-critical traffic.

## Частые ошибки
- Считать, что bottleneck всегда находится в `LLM`.
- Смотреть только на average latency.
- Не различать first-token latency и total completion latency.
- Игнорировать queueing delay, autoscaling lag и provider rate limits.
- Разбирать отдельный сервис вместо всего user-visible path.
- Оптимизировать cost так, что падают throughput или quality.
- Путать high utilization с bottleneck: перегруженный ресурс часто указывает на проблему, но bottleneck определяется влиянием на целевую метрику.
- Смешивать interactive и batch workloads в одной capacity model.

## Метрики / как оценивать
- `p50`, `p95`, `p99` по стадиям.
- Queue depth, queue wait time, dropped work, queue age.
- Saturation ресурсов: CPU, GPU, memory, network, storage.
- Throughput до и после изменений.
- GPU utilization, tokens/sec и batching efficiency.
- Retrieval hit rate, reranker latency, context size, tool success rate.
- Retry rate, timeout rate, 429/5xx rate, circuit-breaker open rate.
- Cost per stage и total cost per successful task.
- Error budget burn rate и доля запросов, нарушивших latency SLO.

## How to stand out in interview
- Сильный кандидат начинает с user-visible метрики и сразу фиксирует critical path, а не перечисляет все возможные компоненты подряд.
- Сильный кандидат разделяет service time и wait time, потому что очередь и contention в production чаще ломают систему сильнее, чем "медленный код".
- Сильный кандидат объясняет trade-off через cause → effect → consequence и связывает его с конкретным решением: batching, caching, model routing, queue isolation, retrieval depth.
- Сильный кандидат проговаривает, как bottleneck будет выглядеть в метриках: `p99`, queue age, saturation, retry storm, error budget burn.
- Сильный кандидат показывает, что bottleneck смещается после оптимизации, и поэтому предлагает итеративный цикл measure → change → re-measure.
- Слабый кандидат говорит "добавим больше серверов" без уточнения, где именно находится ограничение и устранит ли это queueing, rate limit или dependency saturation.
- Слабый кандидат обсуждает только latency и игнорирует throughput, cost, quality и reliability.
- Слабый кандидат предлагает кэш, batching или smaller model как универсальный ответ без разговора о freshness, tail latency, quality floor и blast radius.
- Senior-level сигнал: кандидат выбирает решение под business objective, а не под инженерную эстетику. Если продукт интерактивный, он защищает first-token latency; если workload batch-heavy, он жмёт cost и throughput.
- Senior-level сигнал: кандидат закладывает production reality сразу: noisy neighbors, provider limits, autoscaling lag, multi-tenant skew, observability gaps.
- Senior-level сигнал: кандидат умеет сказать, что не надо оптимизировать. Это отличает архитектурное мышление от набора performance-трюков.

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
