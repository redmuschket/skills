---
name: temporal-pipelines
description: "Используй, когда нужно понять, изменить или добавить фоновый пайплайн на Temporal: workflow, activity, PipelineStarter, PipelinePreconditions, очереди, ретраи, sandbox, workflow.patched, инкрементальную статистику или учёт LLM-токенов."
---

# Фоновые пайплайны на Temporal

Все фоновые пайплайны выполняются как Temporal workflows (`app/temporal/`): поиск аналогов, статистика, определение прототипа, патентная заявка. In-process фонового выполнения больше нет — `asyncio.create_task` не использовать. Деньги и платежи — в скиле `billing-payments`.

## Запуск пайплайна

- Стартер `PipelineStarter` (`app/service/processor.py`, например `ProcessorStatisticsService`) создаёт `job` и его `tasks`, запускает workflow и сразу возвращает `job_id`.
- Workflow ID — `patent-<patent_id>`: один на все пайплайны патента. Второй пайплайн не может стартовать, пока один уже идёт. Стартер читает memo работающего workflow: тот же ключ пайплайна → возвращает id работающего job; другой ключ → отказ 400. У проигравшего гонку job удаляется.
- Если старт не удался, job помечается `FAILED`.
- Перед стартом `PipelinePreconditions` проверяет данные, нужные пайплайну: для статистики — аналог с текстом; для определения прототипа — совпадения. Нет данных → `PipelinePreconditionError` → 400 (фронтенд ждёт именно 400). Первая activity повторяет проверку как non-retryable ошибку.
- Вход workflow несёт `job_id`, `patent_id` и `StepOptions`. Таймауты и ретраи стартер читает из конфига; внутри workflow их не читают.

## Устройство workflow

- Workflow наследуют `PipelineWorkflow` (`workflows/base.py`): `_run_job` помечает job, `_step` — каждую задачу `RUNNING`/`COMPLETED`/`FAILED` через activities статусов.
- Очереди: `pipelines` — workflow и короткие БД-activity (статусы); `external` — шаги к Роспатенту и LLM, с ограничением конкурентности.
- Через границу данных идёт `pydantic_data_converter`: id и небольшие значения. Никогда ORM-объекты или большие тексты.
- Sandbox: в `app/temporal/workflows/` нельзя импортировать `sqlalchemy`, `aiohttp`, `app.service.*`. Pass-through импорт — только через `workflow.unsafe.imports_passed_through()`.
- Activities сами строят процессор на своей сессии (фабрики `core/dependencies/*`) и вызывают его. Процессоры заменяют прежние результаты, поэтому повторы безопасны.
- Изменение логики уже запущенного workflow — только через `workflow.patched`.

## Инкрементальная статистика

- Задачи хранят отпечаток входов своего результата: `meta.inputs`/`previous`, для атрибутов аналогов — по каждому аналогу.
- Шаги, чей сохранённый результат получен из актуальных входов, пропускаются; атрибуты аналогов генерируются только для изменившихся аналогов (`StatisticsInput.skip_steps`, `analog_ids`).
- Если не изменилось ничего, всё пересчитывается заново.

## Учёт LLM-токенов

- `LLMClient` передаёт `usage` каждого ответа сборщику через context variable (`app/service/llm_usage/collector.py`).
- `LLMUsageInterceptor` на external-worker открывает сборщик вокруг каждой попытки шага (шаг берётся из activity ID `job-<id>:<task>`, который задаёт `_step`) и пишет расход в `llm_usage`, включая неудачные попытки.
- Подробно: `docs/reports/2026-10-27-llm-usage.md`.

## Новый пайплайн

1. Имена и вход — в `shared.py`.
2. Workflow — в `app/temporal/`.
3. Activities зарегистрированы в `worker.py`.
4. Стартер — на `PipelineStarter`.
5. Нужные `PipelinePreconditions`; первая activity повторяет проверку как non-retryable ошибку.
6. `StepOptions` (таймауты и ретраи) читает стартер из конфига.
7. Никакого `asyncio.create_task`.

## Перед изменением

- Прочитай ADR 0005 «Background pipelines on Temporal» и профильные отчёты в `docs/reports/`.
- Для уже запущенного workflow — `workflow.patched`.
- Проверь ограничения sandbox на импорты и передачу данных только через `pydantic_data_converter`.
