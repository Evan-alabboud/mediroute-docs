# Kanban-доска MediRoute

Обновляется по мере продвижения. Вся история — в `git log`.

**Легенда:** 👤 владелец · 🏃 sprint · 🔗 ссылка на PR/коммит

**Сводка на 2026-12-20:**
- Sprint 0 ✅ (M0 / Checkpoint 2)
- Sprint 1 ✅ (домен, БД, seed, JWT)
- Sprint 2 ✅ (UC-01, UC-02)
- Sprint 3 ✅ (UC-03, UC-05, AuditLog)
- Sprint 4 ✅ (UC-04, Dashboard, Query endpoints, CRUD, Auth refresh/logout, 162 теста)
- **Backend полностью готов. 162 теста: 133 domain + 29 handler.**
- **Frontend полностью готов.** React 19 + TS + Vite + Mantine 9 + React Query + Recharts
- **Все 4 роли работают в UI: Doctor, Dispatcher, Courier, Admin**
- **E2E в UI:** создать запрос → подобрать → подтвердить → доставить → принять → Fulfilled
- **Admin pages:** больницы, банки, доноры, аудит; Dashboard с графиками; Notifications с unread badge
- **Umbrella repo + README + NuGet.Config + healthcheck fix**
- Следующий шаг: CP3 defense (presentation + demo)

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
| Страница логина | Жаухари Сами | Done | 4 | `f8fc2f6` |
| Axios-клиент + interceptor JWT | Жаухари Сами | Done | 4 | `f8fc2f6` |
| UI: список больниц | Жаухари Сами | Done | 4 | `a14cca8` |
| UI: список банков | Жаухари Сами | Done | 4 | `a14cca8` |
| UI: список доноров | Жаухари Сами | Done | 4 | `a14cca8` |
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
| Форма создания запроса (UI) | Жаухари Сами | Done | 4 | `3fad36e` |
| Экран «Запрос детально» с резервациями (UI) | Жаухари Сами | Done | 4 | `3fad36e` |
| Sequence-диаграммы UC-01, UC-02 (Mermaid) | Гурра Язан | Todo | 2 | — |
## Sprint 3 — Доставка, эскалация, аудит (M3) ✅

| Задача | Владелец | Статус | Sprint | Ссылка |
|---|---|---|---|---|
| Сущности `Courier` и `Delivery` + миграция | Альабуд Иван | Done | 3 | `2c45dfb` |
| Репозитории `ICourierRepository`, `IDeliveryRepository` | Альабуд Иван | Done | 3 | `0a503ce` |
| Seed: тестовые пользователи Dispatcher и Courier | Альабуд Иван | Done | 3 | `6766e93` |
| §8.2 assign-courier | Альабуд Иван | Done | 3 | `2b23c82` |
| §8.3 courier/accept + каскад BloodUnit → InTransit | Альабуд Иван | Done | 3 | `5061053` |
| §8.4 courier/deliver | Альабуд Иван | Done | 3 | `80f94ab` |
| §8.6 courier/fail + карантин `OnHold` | Альабуд Иван | Done | 3 | `80f94ab` |
| §4.3 release + §4.4 discard (вне ERD, безопасность) | Альабуд Иван | Done | 3 | `1c7dd3d` |
| §8.5 hospital/receive + пересчёт `fulfilledUnits` | Альабуд Иван | Done | 3 | `54f8579` |
| UC-05 эскалация: фон. сервис + 2 эндпоинта | Альабуд Иван | Done | 3 | `87d3a6e` |
| AuditLog: сущность + миграция | Альабуд Иван | Done | 3 | `bb257d0` |
| IAuditService + репозиторий | Альабуд Иван | Done | 3 | `171a16f` |
| Аудит в 9 handlers (C1 + C2) | Альабуд Иван | Done | 3 | `e2950c3`, `72be4cc` |
| GET /api/audit + фильтры | Альабуд Иван | Done | 3 | `f19fc4b` |
| Сущность `Notification` + модель | Альабуд Иван | Todo | 3 | — |
| Отправка email (MailKit + MailHog) | Альабуд Иван | Todo | 3 | — |
| Telegram Bot: webhook, привязка chatId | Альабуд Иван | Todo | 3 | — |
| Диспетчер: подтверждение резерваций, назначение курьера (UI) | Жаухари Сами | Done | 4 | `92e3444` |
| Курьер: список заданий, статусы (UI) | Жаухари Сами | Done | 4 | `3d45542` |
| Экран «Уведомления» (UI) | Жаухари Сами | Done | 4 | `6145f8b` |
| Sequence-диаграммы UC-03, UC-04 (Mermaid) | Гурра Язан | Todo | 3 | — |

## Sprint 4 — Эскалация, аналитика, полировка (M4 = Checkpoint 3) ✅
| UC-04 Notifications: сущность + сервисы | Альабуд Иван | Done | 4 | `21baf31`, `076f480` |
| MailHog + MailKit email sender | Альабуд Иван | Done | 4 | `43c8d1f` |
| Фоновый диспетчер уведомлений (30 сек) | Альабуд Иван | Done | 4 | `d2c1b8f`, `43c8d1f` |
| Хуки в 4 handlers (escalation, assign, fail, receive) | Альабуд Иван | Done | 4 | `2c65259`, `3531a34` |
| GET /api/notifications + PATCH /read | Альабуд Иван | Done | 4 | `c3e37fd` |
| RealTelegramSender + config switch | Альабуд Иван | Done | 4 | `7bf5fc4` |
| Telegram link + webhook endpoints | Альабуд Иван | Done | 4 | `c5cf248` |
| Дашборд §13 | Альабуд Иван | Done | 4 | `fb34d13`, `0a25bdb`, `976b63f` |
| Query endpoints §6.2–§6.4 | Альабуд Иван | Done | 4 | `e29ae11`, `664bd45`, `92d4a58` |
| CRUD §3 (Hospital), §4 (BloodBank) | Альабуд Иван | Done | 4 | `7634f34`, `71167d2`, `1b58076` |
| CRUD §5 (Donor), §4.2 (BloodUnit) | Альабуд Иван | Done | 4 | `ada5e31`, `7d4dd8b`, `e55ff37`, `c14399d` |
| Auth: refresh token + logout | Альабуд Иван | Done | 4 | `91a856b`, `bd0bf64` |
| Формальные тесты (162) | Альабуд Иван | Done | 4 | `10c0dfd`, `7ee928a`, `0028d11`, `21c9309`, `e4ccc6d`, `8a2717b`, `82cc8c9`, `3a95537` |
| README + Umbrella repo + NuGet.Config + healthcheck | Альабуд Иван | Done | 4 | `099be57`, `b1367e2` |
| Frontend Session 1: foundation (auth, layout, login, router) | Жаухари Сами | Done | 4 | `f8fc2f6` |
| Frontend Session 2: doctor flow (create, list, detail, cancel) | Жаухари Сами | Done | 4 | `3fad36e` |
| Frontend Session 3: dispatcher flow (list, confirm, assign courier) | Жаухари Сами | Done | 4 | `92e3444` |
| Frontend Session 4: courier flow (my deliveries, accept, deliver, fail) | Жаухари Сами | Done | 4 | `3d45542` |
| Frontend Session 5: notifications inbox, hospital receive, escalations | Жаухари Сами | Done | 4 | `6145f8b` |
| Frontend Session 6a: dashboard (cards, chart, stock bars) | Жаухари Сами | Done | 4 | `5435c9c` |
| Frontend Session 6b: admin pages (hospitals, blood banks, donors, audit) | Жаухари Сами | Done | 4 | `a14cca8` |
| Frontend polish: Table.ScrollContainer (overflow fix) | Жаухари Сами | Done | 4 | `d1f09f9` |
| Frontend polish: unread notifications badge в сайдбаре | Жаухари Сами | Done | 4 | `a9fe0de` |
| Backend: GET /api/couriers (gap закрыт) | Альабуд Иван | Done | 4 | `9d77d3d` |
| Backend: GET /api/deliveries/mine (gap закрыт) | Альабуд Иван | Done | 4 | `71b8d22` |
*(заполняется по мере приближения)*
