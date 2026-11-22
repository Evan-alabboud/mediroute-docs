# Kanban-доска MediRoute

Обновляется по мере продвижения. Вся история — в `git log`.

**Легенда:** 👤 владелец · 🏃 sprint · 🔗 ссылка на PR/коммит

**Сводка на 2026-11-22:**
- Sprint 0 — закрыт (M0 / Checkpoint 2 достигнут)
- Sprint 1 — почти закрыт: домен, БД, seed, JWT — готовы; CRUD справочников и фронтенд — в работе
- Sprint 2 — backend-часть закрыта: UC-01 и UC-02 работают end-to-end (создание запроса + автоподбор с резервациями)
- Backend: 9 сущностей из 13 в ERD реализованы в коде (добавлена `BloodUnitReservation`); остальные (`Courier`, `Delivery`, `Notification`, `AuditLog`) — Sprint 3
- Следующий шаг: UC-03 (назначение и доставка единиц крови)

## Sprint 0 — Подготовка (M0 = Checkpoint 2) ✅

| Задача | Владелец | Статус | Sprint | Ссылка |
|---|---|---|---|---|
| Инициализация solution (4 проекта) | Альабуд Иван | Done | 0 | `17691bc` |
| Docker-compose для Postgres | Альабуд Иван | Done | 0 | `7d616f7` |
| Инициализация Vite + React + Mantine | Жаухари Сами | Done | 0 | commit |
| Устав проекта | Гурра Язан | Done | 0 | `00-charter.md` |
| Use cases | Гурра Язан | Done | 0 | `01-use-cases.md` |
| ERD | Гурра Язан | Done | 0 | `02-erd.md` |
| API-контракты | Гурра Язан | Done | 0 | `03-api-contracts.md` |
| Roadmap | Альабуд Иван | Done | 0 | `04-roadmap.md` |
| README с инструкцией запуска | Альабуд Иван | Todo | 0 | — |
| GitHub-репозитории созданы | Альабуд Иван | Todo | 0 | — |
| Hello-World baseline (API + Frontend + DB) | Альабуд Иван | Done | 0 | `7d616f7` |

## Sprint 1 — Фундамент домена (M1) 🚧

| Задача | Владелец | Статус | Sprint | Ссылка |
|---|---|---|---|---|
| Доменные сущности (8 шт: Role, User, Hospital, BloodBank, Donor, BloodUnit, BloodRequest, BloodCompatibility) | Альабуд Иван | Done | 1 | `7b7bd85` |
| DbContext + первая миграция | Альабуд Иван | Done | 1 | `7b7bd85` |
| Seed: Role, BloodCompatibility | Альабуд Иван | Done | 1 | `a1b15c2` |
| JWT access-токен, BCrypt, `/auth/login` | Альабуд Иван | Done | 1 | `7e898a6` |
| Refresh-токен + `/auth/refresh` | Альабуд Иван | Todo | 1 | — |
| CRUD: Hospital | Альабуд Иван | Todo | 1 | — |
| CRUD: BloodBank | Альабуд Иван | Todo | 1 | — |
| CRUD: Donor | Альабуд Иван | Todo | 1 | — |
| Страница логина | Жаухари Сами | Todo | 1 | — |
| Axios-клиент + interceptor JWT | Жаухари Сами | Todo | 1 | — |
| UI: список больниц | Жаухари Сами | Todo | 1 | — |
| UI: список банков | Жаухари Сами | Todo | 1 | — |
| UI: список доноров | Жаухари Сами | Todo | 1 | — |
| Тест-кейсы для UC-01…UC-05 | Гурра Язан | Todo | 1 | — |

## Sprint 2 — Ядро бизнес-логики (M2) ✅ (backend-часть)

| Задача | Владелец | Статус | Sprint | Ссылка |
|---|---|---|---|---|
| UC-01: `POST /api/blood-requests` (создание, SLA, валидация) | Альабуд Иван | Done | 2 | `ab55d5b` |
| `IBloodCompatibilityChecker` + реализация по справочнику | Альабуд Иван | Done | 2 | `8f3f525` |
| Сущность `BloodUnitReservation` + миграция | Альабуд Иван | Done | 2 | `75c0d70` |
| Алгоритм автоподбора (UC-02): совместимость → фильтр по сроку → сортировка по расстоянию и свежести | Альабуд Иван | Done | 2 | `a0899c1` |
| Расширить ответ `POST /api/blood-requests` полем `proposedReservations` | Альабуд Иван | Done | 2 | `a0899c1` |
| `POST /api/blood-requests/{id}/rematch` (§7.1) | Альабуд Иван | Todo | 2 | — |
| `GET /api/blood-requests/{id}/candidates` (§7.2) | Альабуд Иван | Todo | 2 | — |
| `BloodUnit`: регистрация, срок годности по `Component`, статус-машина (CRUD §4.2) | Альабуд Иван | Todo | 2 | — |
| Форма создания запроса (UI) | Жаухари Сами | Todo | 2 | — |
| Экран «Запрос детально» с резервациями (UI) | Жаухари Сами | Todo | 2 | — |
| Sequence-диаграммы UC-01, UC-02 (Mermaid) | Гурра Язан | Todo | 2 | — |
## Sprint 3 — Доставка и уведомления (M3)

*(заполняется по мере приближения)*

## Sprint 4 — Эскалация, аналитика, полировка (M4 = Checkpoint 3)

*(заполняется по мере приближения)*
