---
name: docs-conventions
description: "Используй, когда нужно написать или найти документацию, ADR либо отчёт, а также когда нужно вспомнить, на каком языке писать код, комментарии, docstrings и docs."
---

# Документация, ADR и язык

## Правила

- Документация и ADR пишутся на русском.
- Код, комментарии и docstrings — на английском.
- Перед изменением сервисов, процессоров, статусов job/task или Temporal-кода прочитай профильный ADR в `docs/adr/`.
- Архитектурные решения лежат в `docs/adr/`, расследования и отчёты — в `docs/reports/`.
- Стандарты кода — `docs/development/coding-standards.md`.
- Деплой и ассеты — `deploy/`, инструкция — `deploy/README.md`.

## ADR

| ADR | О чём |
|---|---|
| ADR 0001 | `create`/`update` сервисов принимают доменные dataclasses напрямую. |
| ADR 0002 | Процессоры, `UnitOfWork` и сессия статусов job. |
| ADR 0004 | Прогресс в UI выводится из таблиц `jobs`/`tasks`. |
| ADR 0005 | Фоновые пайплайны на Temporal. |

## Карта отчётов

| Тема | Отчёт |
|---|---|
| Доступ к патентам | `docs/reports/2026-10-28-patent-access.md` |
| Использование LLM | `docs/reports/2026-10-27-llm-usage.md` |
| Биллинг | `docs/reports/2026-10-27-billing.md` |
| Пополнения через YooKassa | `docs/reports/2026-10-27-payments-yookassa.md` |
| Организации | `docs/reports/2026-10-27-organizations.md` |
| Подтверждение email | `docs/reports/2026-10-28-email-verification.md` |
| Биллинг: дополнения | `docs/reports/2026-10-28-billing-extras.md` |
| Cookie-политика | `docs/reports/2026-10-27-cookie-policy.md` |
| Обязательные согласия | `docs/reports/2026-10-28-required-consents.md` |
| Мониторинг | `docs/reports/2026-10-28-monitoring.md` |
