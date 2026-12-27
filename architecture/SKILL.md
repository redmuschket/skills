---
name: architecture
description: "Используй, когда нужно поднять стандартный каркас app и core на FastAPI и SQLAlchemy или добавить сущность по слоям domain → ORM → mapper → repository → service → DTO → HTTP, а также когда нужно изменить роут, сервис или процессор."
---

# Архитектура: app, core и HTTP

Стек: FastAPI-монолит (Python 3.12), Postgres через SQLAlchemy 2 и advanced-alchemy; фоновые пайплайны — на Temporal.

Скил задаёт базовый каркас `app` + `core` и правила изменения уже существующего кода. Процессоры, `UnitOfWork`, статусы job/task и Temporal — расширения для многошаговых и фоновых сценариев, а не обязательная часть стандартного каркаса.

## 1. Стандартный каркас

```text
main.py                       # composition root: create_app(), lifespan, include_router
app/
  http/                       # только HTTP-транспорт
    routes/<entity>.py
    request_models/<entity>.py
    response_models/<entity>.py
    exception_handlers.py
  service/                    # прикладные сценарии и доступ к данным
    base.py
    <entity>/
      service.py              # бизнес-логика сценария
      repository.py           # запросы и сохранение
core/                         # ядро; не импортирует app, кроме composition root
  domain/<entity>.py          # доменные dataclasses
  dto/<entity>.py             # входы и фильтры сценариев
  data_mapper/<entity>.py     # domain ↔ ORM / DTO
  db/
    db.py
    models/<entity>.py        # <Entity>Model — SQLAlchemy ORM
  enum/
  exceptions/
  settings/
  logger.py
  dependencies/               # composition root: FastAPI Depends и фабрики
```

Правила зависимостей:

- `app/http` знает только HTTP и сервисы: в БД он ходит через сервис, полученный из `Depends`, а не через сессию.
- `app/service` — сервисы и репозитории; сервис знает домен, DTO и репозиторий, но не FastAPI.
- `core` — домен и инфраструктура. Он не импортирует `app`; исключение — composition root `core/dependencies/`, где допустимы импорты `app.service.*`. Если DI живёт в `app/dependencies/` или `app/http/dependencies/`, исключение не нужно.
- `core/domain` — чистый Python: dataclasses, value objects, инварианты. Запрещены SQLAlchemy, FastAPI, Pydantic-схемы запросов/ответов, импорт `core.db.models` и `app`.
- `core/db/models` — только отображение на таблицы. Бизнес-правил, запросов и HTTP здесь нет.
- `main.py` — composition root приложения: создаёт `FastAPI`, регистрирует роутеры и обработчики исключений, управляет lifespan.

## 2. Контракт слоёв

| Слой | Отвечает за | Запрещено |
|---|---|---|
| `core/domain/<entity>.py` | доменную модель, value objects, инварианты | ORM-поля, SQLAlchemy, FastAPI, Pydantic-схемы, импорт `app` и `core.db.models` |
| `core/dto/<entity>.py` | DTO входов, фильтров и результатов сценария | Pydantic-модели HTTP-запроса/ответа |
| `core/db/models/<entity>.py` | ORM-модель `<Entity>Model`: колонки, связи | бизнес-логику, запросы, HTTP |
| `core/data_mapper/<entity>.py` | `to_domain`, `to_model`/`apply`, DTO ↔ domain | запросы к БД и бизнес-решения |
| `app/service/<entity>/repository.py` | `select`, фильтры, сортировку, пагинацию, eager loading, сохранение | бизнес-правила, HTTP-ошибки, `commit` |
| `app/service/<entity>/service.py` | бизнес-правила, проверки, сценарий, оркестровку репозиториев; принимает и возвращает domain/DTO | `select`/`session.execute`, `HTTPException`, `commit`, работу с ORM-полями напрямую |
| `app/http/...` | `APIRouter`, Pydantic-схемы запроса/ответа, `Depends`, статусы, заголовки, DTO → response | SQL, бизнес-логику, работу с ORM и сессией |

- Репозиторий работает с ORM и возвращает ORM-модели. В домен их переводит сервис через `core/data_mapper`; наружу сервис отдаёт domain/DTO. ORM-модель не попадает в HTTP-ответ и не подменяет доменную модель.
- Репозиторий: `class <Entity>Repository(SQLAlchemyAsyncRepository[<Entity>Model])` с `model_type = <Entity>Model`. Кастомные запросы — только в нём.
- Сервис: `class <Entity>Service(BaseService[<Entity>Model, <Entity>Repository])` с `repository_type = <Entity>Repository`. Унаследованные generic-операции `BaseService` разрешены, но `select`/`session.execute` и построение запросов остаются в репозитории.
- **Сервисы никогда не коммитят**: транзакцией владеет вызывающий код. В обычном HTTP-сценарии это `get_db`: commit при успехе, rollback при исключении.
- `create`/`update` принимают доменные dataclasses напрямую. Ошибки хранилища переподнимаются как доменные через `BaseService.raise_as`.
- DTO — не HTTP-схема: DTO описывает вход сценария, Pydantic request/response остаётся в `app/http`.

## 3. HTTP — `app/http/`

Тонкие роуты: только валидация Pydantic, `Depends`, декораторы, преобразование request → DTO → service → response model. В них нет бизнес-логики, запросов и работы с ORM. HTTP-статусы и `HTTPException` живут только в HTTP-слое; общие ошибки обрабатываются через `exception_handlers`. Роутеры регистрируются в `main.py`. Стандарты: `docs/development/coding-standards.md`.

- request-модели — `app/http/request_models/<entity>.py`;
- response-модели — `app/http/response_models/<entity>.py`;
- маршруты — `app/http/routes/<entity>.py`.

## 4. DI и сборка

`core/dependencies/` (или `app/dependencies/` в новой раскладке) — composition root: FastAPI `Depends` и фабрики для каждого сервиса и процессора.

- `get_db` даёт сессию запроса и владеет транзакцией: commit при успехе, rollback при исключении;
- `get_session_factory` — `async_sessionmaker` для кода, который сам открывает сессии (фоновые и длительные операции);
- цепочка провайдеров: `get_db` → `get_<entity>_repository(session)` → `get_<entity>_service(repository)` → `Annotated[<Entity>Service, Depends(get_<entity>_service)]` в роуте.

## 5. Золотой путь: добавить сущность

Одна и та же последовательность для каждой новой сущности; эталон — первая полностью готовая вертикаль (например, `user`).

1. `core/domain/<entity>.py` — доменная dataclass-модель, value objects, инварианты.
2. `core/db/models/<entity>.py` — ORM-модель `<Entity>Model`.
3. `core/data_mapper/<entity>.py` — `to_domain`, `to_model`/`apply`.
4. `core/dto/<entity>.py` — DTO входов и фильтров, если они нужны сценарию.
5. `app/service/<entity>/repository.py` — репозиторий: `model_type` и методы запросов/сохранения.
6. `app/service/<entity>/service.py` — сервис: сценарии, проверки, вызов репозитория, возврат domain/DTO; ошибки хранилища — через `raise_as`.
7. `app/http/request_models/<entity>.py` и `app/http/response_models/<entity>.py` — Pydantic-схемы.
8. `app/http/routes/<entity>.py` — тонкие роуты: request → DTO → service → response.
9. DI-фабрики по цепочке из раздела 4.
10. Регистрация роутера в `main.py`, миграция Alembic, тесты.

## 6. Поднять `app` и `core` с нуля

1. `core/settings/` и `core/logger.py`.
2. `core/db/`: engine, `async_sessionmaker`, `get_db`, `get_session_factory`.
3. Одна эталонная вертикаль: domain → ORM → mapper → repository → service.
4. HTTP: request/response-модели, роуты, `exception_handlers`.
5. DI-фабрики и `main.create_app()`: lifespan, регистрация роутеров, health-check.
6. Миграция и smoke-тест.

## 7. Процессоры, `UnitOfWork` и статусы Job/Task

Это расширения для многошаговых и фоновых сценариев.

- `Processor`, оркестраторы и `UnitOfWork` (`app/service/processor.py`) выполняют многошаговые операции в фазах. Каждая БД-фаза — в собственном блоке `async with uow:`, чтобы не держать соединение во время долгих вызовов.
- Записи идемпотентны: удалить старое и создать новое в одной транзакции.
- `JobService` и `TaskService` пишут статус в отдельной короткой сессии на операцию, из фабрики сессий, и никогда — в сессии процессора. Поэтому запись статуса не коммитит бизнес-данные, а `FAILED` переживает откат. Таблицы `jobs`/`tasks` — read-model прогресса для UI.

## 8. Состав `core/`

- `db/models` — SQLAlchemy ORM;
- `domain` — доменные dataclasses;
- `dto` — DTO сценариев;
- `data_mapper` — domain ↔ ORM / DTO;
- `enum`;
- `exceptions`;
- `settings/` — настройки приложения;
- `logger.py` — настройка логов;
- `dependencies/` — composition root (FastAPI DI);
- `decorators`, `manager_prompt` (LLM-промпты из `storage/prompts/`) — при необходимости.

## Чек-лист готовности

- [ ] `core` не импортирует `app`, кроме composition root с DI.
- [ ] `core/domain` не знает SQLAlchemy, FastAPI, Pydantic и ORM-моделей.
- [ ] Роут тонкий: только Pydantic/`Depends`/декораторы; роутер зарегистрирован в `main.py`; запросов и ORM в нём нет.
- [ ] Сервис не коммитит, принимает и возвращает domain/DTO, не строит SQL; ошибки хранилища переподняты через `raise_as`.
- [ ] Запросы (`select`/`session.execute`) есть только в репозитории; репозиторий не коммитит.
- [ ] Новая сущность прошла все слои: domain → ORM → mapper → repository → service → DTO → HTTP → DI → роутер.
- [ ] Приложение импортируется, `create_app()` собирается, smoke-сценарий проходит.
- [ ] Если используются процессоры: каждая БД-фаза в своём `uow`, запись идемпотентна.
- [ ] Если используются статусы job/task: они пишутся только через `JobService`/`TaskService` в отдельной сессии.
- [ ] Перед изменением сервисов, процессоров, статусов или Temporal-кода прочитан профильный ADR из `docs/adr/`.

Фоновые пайплайны — скил `temporal-pipelines`; настройки — `configuration`.
