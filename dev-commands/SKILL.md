---
name: dev-commands
description: "Используй, когда нужно запустить или описать команды разработки: uv, ruff, pytest, Alembic, docker compose, моки внешних сервисов, DAO- и Temporal-тесты, деплой или проверку фронтенда."
---

# Команды разработки патентного ассистента

Проект — FastAPI-монолит (Python 3.12) для AI-ассистированного патентного анализа: парсинг Роспатента, поиск аналогов, статистика атрибутов и совпадений, определение прототипа, генерация патентной заявки через LLM (DeepSeek). Хранилище — Postgres через SQLAlchemy 2 и advanced-alchemy. Фоновые пайплайны переходят на Temporal.

Зависимости — только через `uv`: `uv.lock` коммитится вместе с `pyproject.toml`. Не ставь пакеты через pip или poetry и не правь lock вручную.

## Команды

```bash
uv sync                                   # .venv + dev group (pytest, ruff)

uv run ruff check . && uv run ruff format --check .      # what CI runs
uv run pytest                                            # all tests
uv run pytest test/temporal/test_analog_search_workflow.py::test_name   # single test

uv run alembic upgrade head
uv run alembic check            # CI: models must match migrations
uv run alembic revision --autogenerate -m "..."

docker compose -f compose.dev.yaml --env-file .env.dev up -d --build   # whole dev stack: db, migrations, API, worker, Temporal, frontend, nginx
docker compose -f compose.dev.yaml --env-file .env.dev logs -f backend # backend | worker | frontend | nginx
docker compose -f compose.dev.yaml --env-file .env.dev restart worker  # code is mounted, but the worker does not reload itself
```

## Тесты и проверки

- **CI-гейты:** `uv run ruff check . && uv run ruff format --check .`, `uv run pytest`; для изменений моделей — `uv run alembic check` (модели должны совпадать с миграциями).
- **DAO-тесты** (`test/DAO/`) требуют настоящего Postgres. Фикстура использует `.env.test` (если файла нет — только переменные окружения), но никогда `.env`. Затем она удаляет и заново создаёт все таблицы из моделей в этой базе. **Никогда не направляй DAO-тесты на базу с данными.**
- **Temporal-тесты workflow** используют `WorkflowEnvironment.start_time_skipping`. SDK test server скачивается в `.temporal-test-server/`; каталог переопределяется переменной `TEMPORAL_TEST_SERVER_DIR`.

## Деплой и окружение

- Деплой живёт в этом же репозитории: `compose.dev.yaml` (dev), `compose.prod.yaml` (server), ассеты и документация — в `deploy/` (`deploy/README.md`).
- Фронтенд — отдельный репозиторий, который ожидается рядом с этим: `FRONTEND_PATH`, по умолчанию `../Patent-Formulist-web-app`.
- Код в dev-стеке смонтирован, но **worker сам не перезагружается**: после изменения кода перезапусти его командой `docker compose -f compose.dev.yaml --env-file .env.dev restart worker`.
- Моки внешних сервисов для ручных прогонов: `test/mocks/rospatent_link_server.py` — порт 8091, `test/mocks/rospatent_metadata_server.py` — порт 8092, `test/mocks/llm_server.py` — порт 8093.

## Чек-лист перед сдачей

- [ ] `uv run ruff check . && uv run ruff format --check .` проходит.
- [ ] `uv run pytest` проходит; если тесты не запускались, это названо явно.
- [ ] Изменения моделей сопровождаются миграцией, `uv run alembic check` чист.
- [ ] Если менялся код worker — worker перезапущен.
- [ ] DAO-тесты не были направлены на базу с данными.
