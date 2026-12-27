# Скилы

Набор самостоятельных скилов для агента. Каждый скил — отдельная папка с файлом `SKILL.md`: YAML-frontmatter с `name` и `description`, затем инструкции.

## Список скилов

| Скил | Когда использовать |
|---|---|
| [dev-commands](dev-commands/SKILL.md) | Команды разработки: `uv`, `ruff`, `pytest`, Alembic, `docker compose`, моки, DAO- и Temporal-тесты, деплой, фронтенд. |
| [configuration](configuration/SKILL.md) | Настройки: `Settings`, `config.yaml`, `.env.dev`/`.env.prod`, `ENV_PATHS`, секреты, логирование. |
| [architecture](architecture/SKILL.md) | Слои и правила: тонкие роуты, DI, сервисы без коммитов, процессоры и `UnitOfWork`, статусы job/task. |
| [temporal-pipelines](temporal-pipelines/SKILL.md) | Temporal: стартеры, preconditions, workflow, activities, очереди, sandbox, патчи, инкрементальная статистика, учёт LLM-токенов, новый пайплайн. |
| [billing-payments](billing-payments/SKILL.md) | Деньги: холды, списание и возврат, баланс, лимит участника, пополнения через YooKassa. |
| [organizations](organizations/SKILL.md) | Организации: роли, приглашения, подтверждение email, доступ, плательщик `billing_payers`. |
| [legal-documents](legal-documents/SKILL.md) | Юридические документы: новые редакции, `legal.documents`, согласия `legal_consents`, `ConsentCheck`. |
| [monitoring](monitoring/SKILL.md) | Мониторинг: `/health`, heartbeat воркера, Sentry, Telegram-алерты, `Watchdog`, ротация логов. |
| [docs-conventions](docs-conventions/SKILL.md) | Документация и ADR: что читать перед изменением, где лежат отчёты, язык текстов и кода. |
| [deferred-code-markers](deferred-code-markers/SKILL.md) | Метки отложенного и незавершённого кода: `DEFERRED`, `TODO`, `FIXME`, `HACK`, `XXX`, реестр `docs/DEFERRED.md`. |
| [testing](testing/SKILL.md) | Тесты: когда писать, что сохранять в `test/`, какие временные проверки удалять, как запускать pytest. |

## Как устроено

- Скилы самостоятельные: каждый можно использовать отдельно от остальных.
- Формат `SKILL.md` совместим с каталогами скилов агентов: папку можно положить, например, в `~/.dsh/skills` для DeepSeek Harness или в `.claude/skills` для Claude Code.
- Тексты скилов — на русском; идентификаторы, команды и пути — как в рабочем проекте.
- Ссылки на ADR, отчёты и стандарты кода ведут к документам рабочего репозитория.
