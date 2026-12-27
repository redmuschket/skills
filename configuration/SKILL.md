---
name: configuration
description: "Используй, когда нужно добавить или изменить настройку, разобраться с get_settings, config.yaml, .env.dev/.env.prod, ENV_PATHS, секретами compose, обязательными переменными или логированием."
---

# Конфигурация и настройки

`core/settings.py` на pydantic-settings собирает валидированный `Settings`.

## Откуда берутся значения

Приоритет от высокого к низкому:

1. переменные окружения;
2. `config.yaml` (путь — `CONFIG_YAML_PATH`);
3. значения по умолчанию.

Приложение само env-файлы не читает. Единственное исключение — `load_settings(".env.test")` в DAO-тестах. Compose передаёт переменные из корневых `.env.dev` / `.env.prod` (шаблоны — `.example.env.*`) через `environment:`. Запуск вне Docker не поддерживается.

## Как читать настройки

- `from core.settings import get_settings`: `get_settings()` строит `Settings` при первом вызове и никогда при импорте.
- Сервисы берут свою секцию: `settings.database`, `settings.parser.rospatent`, `settings.llm.deepseek`, `settings.auth`, `settings.temporal`, ...
- Переменные окружения сохраняют плоские имена (`DATABASE_HOST`, `JWT_SECRET_KEY`) и раскладываются по секциям через `ENV_PATHS`.
- `Settings` заморожены (frozen) и читаются один раз за процесс.

## Как менять настройки

- После изменения `.env.dev` или `environment:` в compose **пересоздай контейнеры**: `docker compose -f compose.dev.yaml --env-file .env.dev up -d backend worker`. Простого рестарта недостаточно.
- После изменения смонтированного `config.yaml` достаточно рестарта.
- В тестах переопределяй настройку через `get_settings().model_copy(update=...)` вместе с `monkeypatch`, а не присваиванием.

## Обязательные значения и секреты

- `JWT_SECRET_KEY` (минимум 32 символа) и `ROSPATENT_API_KEY` обязательны. В тестах дефолты берутся из `test/conftest.py`.
- В обоих compose-файлах секреты (`POSTGRES_PASSWORD`, `JWT_SECRET_KEY`, `ROSPATENT_API_KEY`) объявлены как `${VAR:?message}` — без значений по умолчанию.

## Логирование

Хендлеры подключаются в точках входа через `Logger.init_logger(get_settings().log)`. `from core import logger` и `logger.get_logger(__name__)` работают и до этой инициализации.

## Чек-лист при добавлении настройки

- [ ] Поле добавлено в нужную секцию `Settings` и провалидировано.
- [ ] Плоское имя переменной при необходимости отражено в `ENV_PATHS`.
- [ ] Значение добавлено в шаблон `.example.env.*` или в `config.yaml`; секреты в compose — только `${VAR:?message}`.
- [ ] Учтено, что процесс читает настройки один раз: контейнеры пересозданы (env) или сервис перезапущен (config.yaml).
- [ ] Тест переопределяет настройку через `get_settings().model_copy(update=...)` и `monkeypatch`, а не присваиванием.
