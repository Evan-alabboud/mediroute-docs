# MediRoute — Система экстренной дистрибуции крови

Клиент-серверное веб-приложение для координации сети банков крови,
больниц и курьеров при экстренных запросах на переливание.

## Состав команды и роли

| Студент | Роли | Ответственность |
|---|---|---|
| **Альабуд Иван** | Backend-разработчик, Database Engineer, DevOps, **Project Manager** | ASP.NET Core Web API, EF Core, PostgreSQL, Docker, CI, координация команды, roadmap, Kanban |
| **Жаухари Сами** | Frontend-разработчик, UX/UI-дизайнер | React + TypeScript, интерфейс, дизайн-система |
| **Гурра Язан** | Системный аналитик, Бизнес-аналитик | Use cases, ERD, контракты, анализ требований, документация |

## Технологический стек

- **Backend:** ASP.NET Core 8, EF Core 8, C# 12
- **Database:** PostgreSQL 16
- **Frontend:** React 18 + TypeScript + Vite + Mantine
- **Auth:** JWT + refresh tokens
- **Integrations:** Telegram Bot API, SMTP (MailKit + MailHog)
- **DevOps:** Docker, docker-compose
- **Docs:** Markdown + Mermaid

## Документация

- [Устав проекта](docs/00-charter.md)
- [Сценарии использования](docs/01-use-cases.md) *(в работе)*
- [ERD — диаграмма сущностей](docs/02-erd.md) *(в работе)*
- [API-контракты](docs/03-api-contracts.md) *(в работе)*
- [Дорожная карта](docs/04-roadmap.md) *(в работе)*

## Disclaimer

Данный проект является упрощённой образовательной моделью
и не является медицинским изделием. Все решения о переливании
крови принимаются лицензированным медицинским персоналом.