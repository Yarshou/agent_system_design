# Foundations

Эта папка покрывает базовый слой проектирования AI-систем: как правильно понять задачу до выбора модели, инфраструктуры и оптимизаций. Здесь собраны материалы про формулировку требований, нефункциональные требования (Non-Functional Requirements), надёжность, поиск узких мест и структуру ответа на интервью по system design.

Фундамент идёт первым, потому что большинство слабых дизайнов ломаются не на выборе базы данных или фреймворка инференса, а на неверной постановке задачи. Если неправильно понять пользователя, ограничение по задержке, допуски по качеству или бюджет, то даже технически сильная архитектура будет решать не ту проблему.

## Что покрывает эта папка
- Как уточнять требования и превращать их в архитектурные решения.
- Как приоритизировать нефункциональные требования: задержку, пропускную способность, доступность, стоимость, масштабируемость, безопасность и качество.
- Как корректно использовать термины `SLI`, `SLO` и `SLA` в продакшн-системах.
- Как искать bottleneck в end-to-end AI-пайплайне, а не только в типовом backend.
- Как давать структурированный и зрелый ответ на интервью по AI system design.

## Файлы
- [requirements-clarification.md](./requirements-clarification.md)
- [non-functional-requirements.md](./non-functional-requirements.md)
- [sla-slo-sli-basics.md](./sla-slo-sli-basics.md)
- [bottleneck-analysis.md](./bottleneck-analysis.md)
- [system-design-answer-framework.md](./system-design-answer-framework.md)

## Рекомендуемый порядок изучения
1. [requirements-clarification.md](./requirements-clarification.md)
2. [non-functional-requirements.md](./non-functional-requirements.md)
3. [sla-slo-sli-basics.md](./sla-slo-sli-basics.md)
4. [bottleneck-analysis.md](./bottleneck-analysis.md)
5. [system-design-answer-framework.md](./system-design-answer-framework.md)

## Как использовать этот раздел
- Сначала прочитать файлы по порядку, чтобы выстроить общий язык и базовую ментальную модель.
- Перед интервью возвращаться к [requirements-clarification.md](./requirements-clarification.md) и [system-design-answer-framework.md](./system-design-answer-framework.md).
- При разборе production-систем переиспользовать [non-functional-requirements.md](./non-functional-requirements.md), [sla-slo-sli-basics.md](./sla-slo-sli-basics.md) и [bottleneck-analysis.md](./bottleneck-analysis.md).

## Что читать дальше
- [../02-llm-systems/README.md](../02-llm-systems/README.md)
- [../07-scalability-and-reliability/README.md](../07-scalability-and-reliability/README.md)
- [../08-observability/README.md](../08-observability/README.md)
- [../interview/README.md](../interview/README.md)
