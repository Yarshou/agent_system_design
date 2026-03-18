# Фреймворк ответа на system design интервью (System Design Answer Framework)

## Что это
Это не академический шаблон, а рабочий playbook для интервью. Его задача: быстро превратить расплывчатую задачу в управляемый разговор, показать причинно-следственную связь между требованиями и архитектурой и удержать интервью в зоне, где видно инженерную зрелость.

Сильный кандидат не просто "проектирует систему". Он управляет беседой: задаёт рамку, фиксирует assumptions, выбирает порядок обсуждения и переводит интервьюера от требований к архитектуре, потом к рискам и trade-offs.

## Зачем этот фреймворк
Большинство слабых ответов ломаются одинаково: кандидат прыгает сразу к инструментам, перечисляет знакомые паттерны, теряет нить и в конце в спешке добавляет "ну и, конечно, monitoring и retries".

Сильный фреймворк делает другое:

- превращает хаотичный prompt в последовательность решений;
- сразу показывает senior/staff сигнал: ты управляешь scope, а не scope управляет тобой;
- не даёт утонуть в деталях до того, как собрана базовая архитектура;
- создаёт естественные точки синхронизации с интервьюером;
- помогает осознанно выбирать, где идти в глубину, а где оставить design intentionally simple.

## Interview control strategy
Интервью выигрывают не глубиной случайных деталей, а контролем структуры.

### Как вести разговор
- Сначала обозначь план. Не начинай с решения.
- Проговори, как ты будешь отвечать: требования, high-level architecture, critical path, затем deep dive в самый рискованный участок.
- Регулярно синхронизируйся с интервьюером короткими checkpoint-ами.

Рабочая формулировка:

> Сначала быстро уточню requirements и ограничения, затем предложу high-level architecture, после этого пройду critical path и, если вы согласны, углублюсь в самый рискованный компонент.

### Как рано задать структуру
- В первые 60-90 секунд создай рамку ответа.
- Явно отдели functional requirements от non-functional requirements (NFRs).
- Назови, что сейчас в scope, а что пока оставляешь вне scope.

Рабочая формулировка:

> Чтобы не распыляться, я сначала спроектирую core workflow для основной user journey. Multi-region active-active, advanced compliance workflow и edge cases второго порядка пока оставлю вне первого прохода и вернусь к ним после базовой архитектуры.

### Как не дать себя увести в сторону
- Если интервьюер задаёт ранний deep-dive вопрос, не спорь, а свяжи его с общей структурой.
- Не уходи в 10 минут обсуждения одной технологии до того, как зафиксирован request flow.
- Если вопрос уводит в сторону, коротко ответь и вернись к плану.

Рабочая формулировка:

> Да, кэширование здесь важно. Я отмечу его как часть latency strategy, но сначала завершу базовый request path, чтобы было видно, где именно этот cache стоит и что он защищает.

### Как делать reset, если разговор развалился
- Остановись и пересобери картину вслух.
- Суммируй assumptions, текущую архитектуру и открытый вопрос.
- Предложи следующий шаг вместо хаотичного продолжения.

Рабочая формулировка:

> Давайте быстро зафиксирую, где мы находимся. Мы предполагаем B2B SaaS сценарий, приоритеты сейчас: correctness, latency и tenant isolation. Базовый pipeline уже определён. Следующий логичный шаг: разобрать bottleneck в retrieval и fallback path при model failure.

### Ключевые тактики контроля
- Суммируй assumptions после блока уточнений.
- Явно объявляй структуру ответа.
- Перед deep dive проси короткое подтверждение направления.
- Если времени мало, сам закрывай разговор summary и trade-offs, не жди приглашения.

Рабочая формулировка:

> Я могу дальше углубиться либо в scaling path, либо в reliability/failure handling. Я бы выбрал reliability, потому что именно там сейчас основной риск. Подойдёт?

## Decision flow under pressure
Под давлением времени думать надо не "что ещё можно рассказать", а "что создаёт максимум сигнала на минуту ответа".

Приоритет такой:

1. Requirements и ограничения.
2. High-level architecture.
3. Critical path.
4. Один сильный deep dive.
5. Trade-offs, failure modes, metrics.

### Как принимать решения, когда времени мало
- Если prompt неясный, aggressively clarify до уровня, где можно принимать архитектурные решения.
- Если prompt ясен, быстро ставь assumptions и переходи к architecture.
- Если времени осталось мало, прекращай расширять дизайн и начинай упаковывать его в trade-offs и risks.

### Что сокращать первым
- Второстепенные edge cases.
- Длинные рассуждения про выбор конкретного vendor/tool.
- Редкие operational детали, если не они определяют риск системы.
- Альтернативные архитектуры, если уже есть одна согласованная.

### Что усиливать в первую очередь
- Почему именно эти requirements главные.
- Почему архитектура соответствует этим priorities.
- Где bottleneck, failure boundary и degradation path.
- Как система эволюционирует при росте масштаба или требований.

### Как восстанавливаться, если застрял
- Вернись на уровень выше: от компонента к потоку запроса.
- Назови главный риск системы.
- Привяжи обсуждение к requirement или NFR.

Рабочая формулировка:

> Я сейчас ушёл слишком глубоко в storage layout. Вернусь на уровень сервиса целиком: главный вопрос здесь не формат хранения, а как мы держим latency и consistency при росте нагрузки. От этого и будет зависеть выбор слоя хранения.

## What to say vs what to think
На интервью внутреннее мышление и внешняя речь не совпадают. Сильный кандидат думает шире, но говорит структурированно и дозированно.

### Что думать про себя
- Какой здесь настоящий system constraint: latency, correctness, cost, reliability, safety, org complexity?
- Какой один компонент несёт основной риск?
- Какой минимальный дизайн решает задачу без преждевременного over-engineering?
- Где likely bottleneck через 10x нагрузки?
- Что интервьюер, вероятно, захочет проверить в deep dive?

### Что говорить вслух
- Какие assumptions ты фиксируешь.
- Какие требования и NFRs приоритетны.
- Какая high-level architecture закрывает эти priorities.
- Как проходит critical path.
- Какие trade-offs ты принимаешь сознательно.

### Практическое правило
- Думай на два уровня глубже, чем говоришь.
- Озвучивай только то, что двигает интервью вперёд.
- Не транслируй сырой поток мыслей.

Слабая внешняя речь:

> Тут, наверное, можно Kafka, Redis, maybe vector DB, и дальше как-то оркестрировать...

Сильная внешняя речь:

> Я сначала зафиксирую priorities: latency p95 < 300 ms, reasonable answer quality и predictable cost. Под это я бы выбрал retrieval-augmented flow с precomputed embeddings, request-time retrieval и model layer с fallback по качеству/стоимости.

## Основной flow ответа
Ниже не "идеальный" порядок, а порядок, который лучше всего работает в реальном интервью.

### 1. Clarify the problem
Цель этого этапа: получить достаточно контекста для решений. Не собрать весь мир.

Что выяснить:

- кто пользователь и какая основная user journey;
- какой success criterion;
- какие объёмы: QPS, concurrency, data size, growth;
- какие ограничения по latency, reliability, cost, privacy, safety;
- это MVP или mature system;
- какой риск ошибки: неудобство, потеря денег, legal/compliance issue.

Рабочие формулировки:

> Я хочу уточнить user journey, scale и success criteria, потому что без этого выбор архитектуры будет случайным.

> Эта система оптимизируется под latency, correctness или cost? От ответа зависит почти всё дальше.

> Ошибка здесь допустима как "неидеальный ответ" или недопустима как "неправильное финансовое действие"?

Граница остановки:

- после 3-6 сильных вопросов;
- как только стало понятно, что можно выбирать архитектуру;
- если интервьюер не даёт деталей, фиксируй assumptions и двигайся дальше.

### 2. Define scope and priorities
Теперь сузить задачу до проектируемой системы.

Что зафиксировать:

- основной use case;
- что входит в first-pass design;
- что временно вне scope;
- 2-3 главных NFRs.

Рабочая формулировка:

> Я спроектирую single-region version для основного synchronous workflow. Background analytics, multi-region failover и advanced admin tooling пока оставлю вне первого прохода.

Сильный сигнал:

- ты не обещаешь покрыть всё;
- ты защищаешь время на основную архитектуру;
- ты показываешь deliberate prioritization.

### 3. Sketch high-level architecture
Теперь нужен каркас системы, а не каталог технологий.

Покрой:

- entry points: client, API gateway, auth;
- application/service layer;
- async vs sync paths;
- storage and data systems;
- caches, queues, workers;
- observability and control planes;
- AI-specific блоки, если релевантно: retrieval, model serving, orchestration, safety, evaluation.

Рабочая формулировка:

> На high level у меня будет такой flow: клиент идёт в API layer, дальше orchestration service валидирует запрос, читает контекст из retrieval layer, вызывает model/service layer, затем постобработка, logging и async evaluation pipeline.

Правило:

- на этом этапе не объясняй каждую коробку глубоко;
- задача этапа: показать систему целиком за 2-4 минуты.

### 4. Walk the critical path
Именно здесь архитектура становится убедительной.

Нужно пройти один запрос end-to-end:

- что приходит на вход;
- какие проверки выполняются;
- где берутся данные;
- какие синхронные и асинхронные шаги;
- где возникает latency;
- где возможен partial failure;
- как формируется ответ клиенту.

Рабочая формулировка:

> Пройду основной request path. Пользователь отправляет запрос, API проверяет auth и rate limit, orchestration layer собирает tenant context, retrieval service достаёт top-k документов, model layer генерирует ответ, а затем response проходит safety filter и возвращается клиенту. Параллельно мы пишем trace и evaluation events в async pipeline.

### 5. Choose one deep dive
Сильный ответ почти всегда выигрывает у "широко, но неглубоко", если deep dive выбран правильно.

Выбирать deep dive надо по риску:

- retrieval/grounding, если вопрос про knowledge systems;
- serving/caching/batching, если вопрос про scale и latency;
- workflow isolation/tool permissions, если вопрос про agents;
- consistency/sharding, если вопрос про data-heavy platform;
- failure handling/reliability, если вопрос high-stakes.

Перед deep dive:

> Базовый дизайн собран. Дальше логично углубиться либо в retrieval quality, либо в serving latency. Я бы выбрал retrieval, потому что именно он здесь определяет answer quality. Согласны?

### 6. Explain trade-offs and alternatives
Trade-offs надо встроить в ответ, а не оставлять как послесловие.

Что показывать:

- что ты оптимизировал;
- чем заплатил;
- почему это разумно для текущего scope.

Рабочие формулировки:

> Я intentionally оставляю single writer model, потому что здесь важнее predictability и simpler correctness model, чем максимальная write throughput.

> Я не выбираю full event-driven design на первом проходе, потому что основная user journey синхронная, а добавленная operational complexity сейчас не окупается.

### 7. Cover failure modes and mitigations
Это одна из главных границ между mid-level и senior/staff.

Нужно назвать:

- где система ломается;
- как это детектируется;
- как деградирует без катастрофы;
- какие mitigation mechanisms уже встроены.

Минимальный набор:

- dependency timeout;
- hot partition / traffic spike;
- stale cache / stale index;
- queue backlog;
- model/vendor degradation;
- bad data / poisoning / prompt injection, если AI-система;
- noisy neighbor / tenant isolation issue, если multi-tenant.

Рабочая формулировка:

> Если retrieval index временно недоступен, я не блокирую весь сервис. Система деградирует в model-only response с явным quality downgrade флагом, а для high-risk tenants можно, наоборот, fail closed.

### 8. Close with metrics and evolution
Финал ответа должен показать, что ты думаешь как владелец системы, а не как whiteboard narrator.

Закрой три вещи:

- какие метрики докажут, что дизайн работает;
- какой эксперимент или validation plan ты бы запустил;
- как архитектура меняется при росте требований.

Рабочая формулировка:

> Я бы измерял latency p50/p95, task success rate, retrieval hit quality, cost per request и error budget burn. Если нагрузка вырастет в 10 раз, следующий шаг — разделить orchestration и retrieval scaling path, а затем вводить более агрессивный caching и async precomputation.

## Decision heuristics (interview mode)
- Если задача расплывчата: aggressively clarify, затем жёстко фиксируй assumptions и не жди идеальной информации.
- Если интервьюер молчит: сам предложи structure и поведи разговор.
- Если времени мало: перестань расширять архитектуру, резюмируй system shape, назови trade-offs и failure modes.
- Если deep dive навязывают рано: коротко ответь и вернись к общему design.
- Если интервьюер просит выбрать один участок: выбирай bottleneck, risk area или component with hardest trade-off.
- Если не знаешь точную цифру: дай order-of-magnitude estimate и объясни, как он влияет на дизайн.
- Если обсуждение стало слишком theoretical: переведи его в request flow, bottleneck или operating model.
- Если система high-stakes: усиливай correctness, auditability, controlled degradation.
- Если система consumer-scale: усиливай latency, cost efficiency, operability.
- Если вопрос про AI: не ограничивайся model choice, обязательно покрывай grounding, evaluation, safety, observability и fallback behavior.

## Strong vs weak answer patterns
### Weak
- прыжок сразу к tool/vendor;
- нет явной структуры;
- требования вспоминаются после архитектуры;
- перечисление коробок без request flow;
- глубокий dive в случайную деталь;
- формальные trade-offs без приоритетов;
- failure modes и metrics остаются на последние 30 секунд.

### Strong
- сначала requirements и priorities;
- architecture следует из них, а не из любимого стека;
- есть чёткий critical path;
- deep dive выбран по риску;
- trade-offs звучат как deliberate decisions;
- failure handling и observability встроены в design, а не добавлены "для галочки".

### Staff-level
- кандидат управляет темпом интервью;
- заранее задаёт рамку ответа и удерживает её;
- anticipates objections и закрывает их до вопроса;
- выбирает не "самую интересную" тему, а самую стратегически важную;
- связывает архитектуру с operating model, эволюцией системы и business impact;
- умеет упростить дизайн без потери correctness сигнала.

## Real interview failure scenarios
### Застрял в clarification слишком долго
Как распознать:

- прошло 5-7 минут, а архитектуры всё ещё нет;
- вопросы уже не меняют дизайн, а только собирают nice-to-have детали.

Как восстановиться:

> Этого достаточно, чтобы зафиксировать assumptions и перейти к дизайну. Я приму X, Y и Z и дальше покажу архитектуру под эти условия.

### Ушёл в over-engineering
Как распознать:

- проектируешь multi-region, event sourcing, exactly-once и elaborate workflows без явного требования;
- объяснение становится длиннее, а сигнал слабее.

Как восстановиться:

> Я сейчас проектирую систему на более высокий scale/complexity, чем требует prompt. Вернусь к simpler baseline и отмечу, какие механизмы добавил бы только на следующем этапе эволюции.

### Не осталось времени на trade-offs
Как распознать:

- архитектура уже нарисована, но не проговорено, почему она такая;
- интервью подходит к концу, а риски и компромиссы не озвучены.

Как восстановиться:

> Коротко закрою три главных trade-off. Я выбрал A вместо B ради latency, пожертвовал C ради operational simplicity и предусмотрел D как следующий шаг при росте масштаба.

### Забыл failure modes
Как распознать:

- ответ звучит как happy-path demo;
- нет ни одного degradation strategy.

Как восстановиться:

> Перед завершением я бы обязательно проверил, как система ведёт себя при dependency timeout, stale data и traffic spike, потому что именно эти режимы определяют production readiness.

### Потерял нить после вопроса интервьюера
Как распознать:

- отвечаешь на локальный вопрос и забываешь исходный flow;
- разговор становится фрагментированным.

Как восстановиться:

> Я ответил на локальный вопрос про caching. Теперь вернусь к общей схеме: мы были на critical path, и следующий шаг — показать, как система деградирует при отказе retrieval layer.

## Time management strategy
Время нельзя распределять равномерно. Основная цель: успеть показать структуру, один сильный technical judgment и зрелость в trade-offs.

### 30 минут
- Clarification: 3-5 минут
- Scope and priorities: 2-3 минуты
- High-level architecture: 6-8 минут
- Critical path: 5-6 минут
- Deep dive: 5 минут
- Trade-offs, failure modes, metrics: 3-4 минуты

Тактика:

- быстро фиксируй assumptions;
- один deep dive максимум;
- не трать время на вторичные альтернативы;
- к 20-й минуте архитектура уже должна быть собрана.

### 45 минут
- Clarification: 5 минут
- Scope and priorities: 3-4 минуты
- High-level architecture: 8-10 минут
- Critical path: 7-8 минут
- Deep dive: 10 минут
- Trade-offs, failure modes, metrics: 5-7 минут

Тактика:

- есть время на один полноценный deep dive и короткий второй, если интервьюер ведёт туда;
- можно добавить capacity assumptions и evolution path.

### 60 минут
- Clarification: 5-7 минут
- Scope and priorities: 3-5 минут
- High-level architecture: 10-12 минут
- Critical path: 8-10 минут
- Deep dive: 15-18 минут
- Trade-offs, failure modes, metrics: 8-10 минут

Тактика:

- можно глубже пройти data model, scaling path и operational model;
- всё равно не пытайся покрыть всё;
- лучше один сильный дизайн с двумя осмысленными углублениями, чем поверхностный охват всей вселенной.

## Example of a strong answer flow
Ниже не полный ответ, а образец того, как звучит сильный кандидат вживую.

> Сначала быстро уточню контекст. Я правильно понимаю, что это B2B knowledge assistant для внутренних сотрудников, где важнее factual correctness, чем идеально низкая latency?
>
> Тогда я зафиксирую scope так: проектирую основной synchronous Q&A workflow, single-region first pass, multi-region и advanced analytics пока оставляю за рамками.
>
> По NFRs я бы приоритизировал correctness, p95 latency и tenant isolation.
>
> На high level у меня будет API layer, orchestration service, retrieval pipeline, model layer, storage for source documents и async observability/evaluation pipeline.
>
> Пройду основной request path...
>
> Самый рискованный участок здесь не API layer, а retrieval quality и grounding. Если вы согласны, я углублюсь именно туда.
>
> После этого я коротко закрою trade-offs, failure modes и как этот дизайн эволюционирует при росте нагрузки и требований к качеству.

## Ключевые компоненты ответа
- Clarifying questions и explicit assumptions.
- Scope, non-goals и приоритизированные NFRs.
- High-level architecture.
- Critical request path.
- Один осознанно выбранный deep dive.
- Trade-offs и rejected alternatives.
- Failure modes, degradation paths и observability.
- Метрики, validation plan и evolution path.

## Как выбирать глубину
Глубина определяется не тем, что ты знаешь лучше всего, а тем, где у системы главный риск.

- Для RAG/knowledge system: retrieval quality, freshness, grounding, evaluation.
- Для inference platform: batching, routing, autoscaling, caching, tail latency.
- Для agentic system: tool permissions, state management, retries, rollback, isolation.
- Для marketplace/social/feed system: ranking path, fanout strategy, storage hot spots, consistency trade-offs.
- Для payments/regulated domain: correctness, auditability, idempotency, approval workflows, fail-closed behavior.

Рабочее правило:

- сначала correctness относительно задачи;
- затем reliability и operability;
- потом latency/cost optimization;
- потом более сложная эволюция.

## Failure modes фреймворка
Ломается не только система. Ломается и сам ответ.

### Что ломается
- ответ превращается в список технологий;
- кандидат перескакивает между уровнями абстракции;
- нет связи между requirements и архитектурой;
- deep dive выбран случайно;
- концовка смазана, потому что время сгорело раньше.

### Почему
- нет заранее выбранной структуры;
- нет discipline around scope;
- кандидат пытается показать "как много знает", а не "как принимает решения".

### Как детектить вживую
- интервьюер начинает сам собирать твой ответ по кускам;
- ты говоришь больше про компоненты, чем про flow и priorities;
- в любой момент невозможно одним предложением ответить: "какой здесь главный риск?"

### Как исправлять
- вернись к structure checkpoint;
- заново проговори priorities;
- собери high-level architecture одним абзацем;
- выбери один risk area и закончи ответ через trade-offs и failure modes.

## Частые ошибки
- начинать с "я бы использовал Kafka / Redis / vector DB";
- пытаться уточнить всё, прежде чем сделать хоть одно assumption;
- не ограничивать scope;
- описывать boxes, но не request path;
- делать deep dive в знакомую тему вместо важной;
- забывать про degradation strategy;
- объяснять решения без trade-offs;
- тратить финал на повтор архитектуры вместо metrics и risks.

## Метрики оценки сильного ответа
- Structure: интервьюеру с первой минуты ясно, в каком порядке идёт ответ.
- Requirement discipline: решения явно следуют из требований и ограничений.
- Technical judgment: deep dive выбран по реальному риску.
- Trade-off quality: компромиссы конкретны и привязаны к priorities.
- Production realism: покрыты failure modes, observability, degradation.
- Communication control: кандидат не теряет нить и умеет делать reset.
- Staff signal: видно управление scope, anticipatory thinking и эволюцию дизайна.

## Вопросы на интервью
- Какие 2-3 requirements здесь определяют весь дизайн?
- Что ты deliberately оставляешь вне первого прохода?
- Где у этой системы основной bottleneck или risk area?
- Почему выбран именно этот deep dive?
- Как система деградирует при отказе ключевой зависимости?
- Какие метрики покажут, что дизайн работает в production?
- Как бы ты упростил или усилил архитектуру при изменении scale/constraints?

## Связанные темы
- [requirements-clarification.md](./requirements-clarification.md)
- [non-functional-requirements.md](./non-functional-requirements.md)
- [bottleneck-analysis.md](./bottleneck-analysis.md)
- [../interview/answer-structure.md](../interview/answer-structure.md)
- [../interview/deep-dive-checklist.md](../interview/deep-dive-checklist.md)
