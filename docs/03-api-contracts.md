# API-контракты MediRoute

Документ описывает REST API системы MediRoute. Контракты
струппированы по сценариям использования (UC-01…UC-05) и
служебным операциям. Документ является **источником истины**
для backend-разработчика и frontend-разработчика до момента
генерации OpenAPI/Swagger из кода.

**Автор документа:** Гурра Язан (системный / бизнес-аналитик).
**Технический ревьюер:** Альабуд Иван (backend).
**Согласовано с командой:** Жаухари Сами.

---

## Общие соглашения

### Базовый URL
```
http://localhost:8080/api
```

### Аутентификация
Все защищённые эндпоинты требуют заголовок:
```
Authorization: Bearer <jwt>
```

JWT выдаётся после `POST /api/auth/login`. Время жизни access-токена — 15 минут,
refresh-токена — 7 дней.

### Роли и доступ

| Роль | Сокращение |
|---|---|
| Администратор | `Admin` |
| Диспетчер банка крови | `Dispatcher` |
| Медицинский работник больницы | `Doctor` |
| Курьер | `Courier` |

### Формат ответа

Все успешные ответы возвращают JSON. Все ошибки — единый формат:
```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Некорректные данные",
    "details": [
      { "field": "requestedUnits", "message": "Должно быть ≥ 1" }
    ]
  }
}
```

### Коды ошибок

| HTTP | `code` | Значение |
|---|---|---|
| 400 | `VALIDATION_FAILED` | Ошибки валидации входных данных |
| 401 | `UNAUTHORIZED` | Нет или просрочен JWT |
| 403 | `FORBIDDEN` | Роль не имеет доступа |
| 404 | `NOT_FOUND` | Сущность не найдена |
| 409 | `CONFLICT` | Нарушение бизнес-инварианта |
| 422 | `BUSINESS_RULE_VIOLATION` | Доменное правило нарушено |
| 500 | `INTERNAL_ERROR` | Непредвиденная ошибка |

### Пагинация

Списки поддерживают `?page=1&pageSize=20` (по умолчанию 1 / 20, максимум 100).
Ответ содержит `items`, `page`, `pageSize`, `total`.

### Идентификаторы

Все ID — UUID v4 (строки вида `"550e8400-e29b-41d4-a716-446655440000"`).

---

## 1. Аутентификация

### 1.1 `POST /api/auth/login`

Аутентификация пользователя.

**Доступ:** публичный.

**Body:**
```json
{
  "email": "doctor@hospital-1.ru",
  "password": "secret123"
}
```

**Успех (200):**
```json
{
  "accessToken": "eyJhbGciOi...",
  "refreshToken": "dGhpc2lz...",
  "expiresIn": 900,
  "user": {
    "id": "550e8400-...",
    "email": "doctor@hospital-1.ru",
    "fullName": "Иванов Иван",
    "role": "Doctor"
  }
}
```

**Ошибки:**
- `401 UNAUTHORIZED` — неверный email или пароль
- `403 FORBIDDEN` — пользователь деактивирован (`IsActive = false`)

### 1.2 `POST /api/auth/refresh`

Обновление access-токена.

**Body:** `{ "refreshToken": "..." }`

**Успех (200):** `{ "accessToken": "...", "expiresIn": 900 }`

**Ошибки:** `401` — токен невалиден/просрочен.

### 1.3 `POST /api/auth/logout`

Инвалидация refresh-токена.

**Доступ:** authenticated.

**Успех (204):** пустое тело.

---

## 2. Справочники

### 2.1 `GET /api/reference/roles`

Список ролей.

**Доступ:** `Admin`.

**Успех (200):**
```json
[
  { "id": "...", "name": "Admin", "description": "Администратор системы" },
  { "id": "...", "name": "Dispatcher", "description": "Диспетчер банка крови" },
  { "id": "...", "name": "Doctor", "description": "Медицинский работник" },
  { "id": "...", "name": "Courier", "description": "Курьер" }
]
```

### 2.2 `GET /api/reference/compatibility`

Справочник совместимости групп крови.

**Доступ:** authenticated.

**Успех (200):**
```json
[
  { "donorGroup": "O", "donorRh": "negative", "recipientGroup": "O", "recipientRh": "negative", "isCompatible": true },
  { "donorGroup": "O", "donorRh": "negative", "recipientGroup": "A", "recipientRh": "positive", "isCompatible": true }
]
```

### 2.3 `GET /api/reference/sla`

SLA-политики по уровням срочности.

**Доступ:** `Admin`, `Dispatcher`.

**Успех (200):**
```json
[
  { "urgency": "planned", "slaMinutes": 1440 },
  { "urgency": "urgent", "slaMinutes": 240 },
  { "urgency": "emergency", "slaMinutes": 60 }
]
```

---

## 3. Управление больницами (Admin)

### 3.1 `GET /api/hospitals`

Список больниц с пагинацией.

**Доступ:** authenticated.

**Query:** `?page=1&pageSize=20&active=true&search=...`

**Успех (200):**
```json
{
  "items": [
    {
      "id": "...",
      "name": "Городская больница №1",
      "address": "ул. Ленина, 10",
      "latitude": 55.751244,
      "longitude": 37.618423,
      "contactPhone": "+7 (495) 123-45-67",
      "isActive": true,
      "createdAt": "2024-09-01T12:00:00Z"
    }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 1
}
```

### 3.2 `POST /api/hospitals`

Создание больницы.

**Доступ:** `Admin`.

**Body:**
```json
{
  "name": "Городская больница №2",
  "address": "ул. Пушкина, 5",
  "latitude": 55.760000,
  "longitude": 37.620000,
  "contactPhone": "+7 (495) 987-65-43"
}
```

**Успех (201):** объект больницы с `id`, заголовок `Location: /api/hospitals/{id}`.

**Ошибки:**
- `400 VALIDATION_FAILED` — пустые обязательные поля
- `422` — координаты не в диапазоне широты/долготы

### 3.3 `PATCH /api/hospitals/{id}`

Частичное обновление.

**Доступ:** `Admin`.

**Body:** любой поднабор полей из `POST`.

**Успех (200):** обновлённый объект.

### 3.4 `DELETE /api/hospitals/{id}`

Мягкое удаление (`IsActive = false`).

**Доступ:** `Admin`.

**Успех (204):** пусто.

**Ошибки:** `409 CONFLICT` — есть активные запросы от больницы.

---

## 4. Управление банками крови (Admin)

Эндпоинты аналогичны §3 для сущности `BloodBank`:
`GET/POST/PATCH/DELETE /api/blood-banks`.

**Дополнительно:**
### Жизненный цикл единицы крови (`BloodUnit.Status`)

| Значение | Значение | Допустимые переходы |
|---|---|---|
| `Available` | Готова к резервированию | → `Reserved` |
| `Reserved` | Зарезервирована под запрос | → `InTransit` (курьер принял), → `OnHold` (доставка провалилась до приёма) |
| `InTransit` | В пути с курьером | → `Used` (больница приняла), → `OnHold` (доставка провалилась) |
| `Used` | Использована в переливании | терминальный |
| `OnHold` | Карантин после неудачной доставки | → `Available` (кровь пригодна), → `Discarded` (кровь повреждена) |
| `Discarded` | Списана | терминальный |
| `Expired` | Просрочена | терминальный (backlog, не реализовано в MVP) |

**Примечание:** `OnHold` — новое состояние, добавленное в ходе разработки UC-03. Логика: при неудаче доставки единицы крови не возвращаются автоматически в оборот и не списываются — они попадают в карантин. Решение о возврате или списании принимает диспетчер/администратор по согласованию с врачом (см. §4.3, §4.4).

### 4.1 `GET /api/blood-banks/{id}/units`

Единицы крови в банке.

**Доступ:** `Admin`, `Dispatcher` (только своего банка).

**Query:** `?bloodGroup=A&rhFactor=positive&status=Available&page=1`

**Успех (200):** пагинированный список `BloodUnit` с полями:
`id`, `bloodGroup`, `rhFactor`, `component`, `collectedAt`, `expiresAt`, `status`, `storageLocation`, `donorCode`.

### 4.2 `POST /api/blood-banks/{id}/units`

Регистрация новой единицы крови.

**Доступ:** `Admin`, `Dispatcher` (своего банка).

**Body:**
```json
{
  "donorId": "...",
  "bloodGroup": "A",
  "rhFactor": "positive",
  "component": "erythrocytes",
  "collectedAt": "2024-10-01T10:00:00Z",
  "storageLocation": "Стеллаж B-3"
}
```

**Успех (201):** объект `BloodUnit` со сроком годности, вычисленным по `component`.

**Ошибки:**
- `422 BUSINESS_RULE_VIOLATION` — донор не соответствует критериям (возраст, вес, интервал)
- `404` — донор не найден

---
### 4.3 `POST /api/blood-units/{id}/release`

Возврат единицы крови из карантина (`OnHold`) в доступный запас (`Available`).

**Доступ:** `Admin`, `Dispatcher`.

**Применение:** после неудачной доставки (UC-03 §8.6) единицы попадают в `OnHold`. Диспетчер/администратор связывается с врачом, получает подтверждение, что кровь пригодна, и возвращает её в оборот через этот эндпоинт.

**Успех (200):**
```json
{
  "id": "...",
  "status": "Available"
}
---
## 5. Управление донорами (Admin, Dispatcher)

### 5.1 `GET /api/donors`

Список доноров.

**Query:** `?bloodGroup=A&rhFactor=positive&active=true&page=1`

**Успех (200):** пагинированный список с полями `id`, `anonymizedCode`, `bloodGroup`, `rhFactor`, `totalDonations`, `lastDonationAt`, `isActive`.

### 5.2 `POST /api/donors`

Регистрация донора.

**Доступ:** `Admin`, `Dispatcher`.

**Body:**
```json
{
  "bloodGroup": "A",
  "rhFactor": "positive",
  "dateOfBirth": "1990-05-15",
  "weightKg": 72.5,
  "contactPreference": "email"
}
```

**Успех (201):** объект с автоматически сгенерированным `anonymizedCode` (формат `DON-YYYY-NNNNN`).

**Ошибки:** `422` — возраст вне 18–65 или вес < 50 кг.

### 5.3 `GET /api/donors/{id}`

Профиль донора.

**Успех (200):** полный объект + список его `BloodUnit` (без PII).

---

## 6. UC-01 — Создание запроса на кровь

### 6.1 `POST /api/blood-requests`

Создание запроса.

**Доступ:** `Doctor`.

**Body:**
```json
{
  "bloodGroup": "A",
  "rhFactor": "positive",
  "requestedUnits": 3,
  "urgency": "emergency",
  "clinicalReason": "Массивное кровотечение после ДТП, пациент 45 лет"
}
```

**Успех (201):** объект `BloodRequest` со статусом `Pending`, вычисленным `slaDeadline`, а также массив `proposedReservations` (результат автоматического подбора).
```json
{
  "id": "...",
  "status": "Pending",
  "slaDeadline": "2024-10-01T13:00:00Z",
  "requestedUnits": 3,
  "fulfilledUnits": 0,
  "proposedReservations": [
    {
      "id": "...",
      "bloodUnitId": "...",
      "bloodBank": { "id": "...", "name": "Банк крови №1" },
      "distanceKm": 2.3,
      "expiresAt": "2024-11-10T10:00:00Z",
      "status": "Proposed"
    }
  ]
}
```

**Ошибки:**
- `400` — отсутствует `clinicalReason` при `emergency`
- `403` — пользователь не привязан к больнице
- `422` — больница неактивна

**Примечание:** если после подбора ни одной подходящей единицы не найдено, запрос всё равно создаётся со статусом `NoStockAvailable`. Ошибка не возвращается — это валидный бизнес-кейс.

### 6.2 `GET /api/blood-requests`

Список запросов с фильтрами.

**Доступ:** `Doctor` (только своей больницы), `Dispatcher`, `Admin`.

**Query:** `?status=Pending&urgency=emergency&hospitalId=...&page=1`

**Успех (200):** пагинированный список.

### 6.3 `GET /api/blood-requests/{id}`

Детали запроса.

**Успех (200):** полный объект с вложенными `reservations`, `deliveries`, `auditTrail`.

### 6.4 `POST /api/blood-requests/{id}/cancel`

Отмена запроса.

**Доступ:** `Doctor` (своей больницы), `Admin`.

**Успех (200):** объект со статусом `Cancelled`. Все `Proposed`-резервации → `Cancelled`.

**Ошибки:** `409 CONFLICT` — запрос уже `Fulfilled`.

---

## 7. UC-02 — Автоматический подбор

### 7.1 `POST /api/blood-requests/{id}/rematch`

Повторный запуск подбора.

**Доступ:** `Dispatcher`, `Admin`.

**Применение:** запрос в статусе `Pending` или `NoStockAvailable`.

**Успех (200):** обновлённый `BloodRequest` + новые `proposedReservations`. Старые `Proposed` → `Rejected`.

**Ошибки:** `409` — запрос уже `Fulfilled` или `Cancelled`.

### 7.2 `GET /api/blood-requests/{id}/candidates`

Просмотр кандидатов без резервирования (read-only).

**Доступ:** `Dispatcher`.

**Успех (200):** список совместимых единиц с расчётом расстояния и срока годности. **Не создаёт** резерваций.

---

## 8. UC-03 — Назначение и доставка

### 8.1 `POST /api/blood-requests/{id}/reservations/confirm`

Подтверждение выбранных резерваций.

**Доступ:** `Dispatcher` (своего банка).

**Body:**
```json
{
  "reservationIds": ["...", "...", "..."]
}
```

**Успех (200):**
```json
{
  "bloodRequest": { "id": "...", "status": "Pending", "fulfilledUnits": 0 },
  "deliveries": [
    { "id": "...", "sequenceNumber": 1, "sourceBloodBankId": "...", "status": "AwaitingCourier" }
  ]
}
```

**Поведение:**
- Подтверждённые резервации → `Confirmed`
- Неподтверждённые `Proposed` → `Rejected`
- `BloodUnit` → `Reserved`
- Создаются `Delivery`-записи, по одной на каждый банк-источник (multi-source)
- Каждой `Delivery` присваивается `sequenceNumber` в рамках запроса

**Ошибки:**
- `422` — среди `reservationIds` есть резервации другого банка (для `Dispatcher`)
- `409` — одна из резерваций уже не в статусе `Proposed`

### 8.2 `POST /api/deliveries/{id}/assign-courier`

Назначение курьера на доставку.

**Доступ:** `Dispatcher`.

**Body:** `{ "courierId": "..." }`

**Успех (200):** `Delivery` с полем `courier`, `assignedAt`.

**Ошибки:**
- `404` — курьер не найден
- `422` — курьер не `Available` или из другого банка

### 8.3 `POST /api/deliveries/{id}/courier/accept`

Принятие задания курьером.

**Доступ:** `Courier` (только назначенный).

**Успех (200):** `status = InTransit`, `pickedUpAt = now`.

**Ошибки:** `403` — курьер не назначен на эту доставку.

### 8.4 `POST /api/deliveries/{id}/courier/deliver`

Курьер отметил «доставлено».

**Доступ:** `Courier`.

**Успех (200):** `status = Delivered`, `deliveredAt = now`.

### 8.5 `POST /api/deliveries/{id}/hospital/receive`

Медицинский работник подтвердил получение.

**Доступ:** `Doctor` (больницы-получателя).

**Успех (200):**
- `status = Received`, `receivedAt = now`
- Соответствующие `BloodUnit` → `Used`
- `BloodRequest.fulfilledUnits` пересчитывается по всем `Received`-доставкам
- Если `fulfilledUnits >= requestedUnits` → `BloodRequest.status = Fulfilled`, иначе → `PartiallyAvailable`

### 8.6 `POST /api/deliveries/{id}/courier/fail`

Курьер сообщил о неудаче.

**Доступ:** `Courier`.

**Body:** `{ "reason": "ДТП на маршруте" }`

**Успех (200):** `status = Failed`, `failureReason` записан. Диспетчеру отправляется уведомление.

**Ошибки:** `409` — доставка уже `Received`.

---

## 9. UC-04 — Уведомления

### 9.1 `GET /api/notifications`

Список уведомлений текущего пользователя.

**Доступ:** authenticated.

**Query:** `?status=Pending&type=Escalation&page=1`

**Успех (200):** пагинированный список уведомлений пользователя.

### 9.2 `PATCH /api/notifications/{id}/read`

Отметить уведомление как прочитанное.

**Доступ:** authenticated (только своё).

**Успех (200):** объект с `readAt = now`.

### 9.3 `POST /api/users/me/telegram/link`

Привязка Telegram-чата к аккаунту.

**Доступ:** authenticated.

**Body:** `{ "chatId": "123456789" }`

**Успех (200):** `telegramChatId` сохранён.

### 9.4 `POST /api/telegram/webhook`

Webhook для Telegram Bot API.

**Доступ:** публичный (защищён секретным токеном в заголовке `X-Telegram-Bot-Api-Secret-Token`).

**Body:** стандартный Telegram Update.

**Успех (200):** `{ "ok": true }`.

---

## 10. UC-05 — Эскалация

### 10.1 `GET /api/escalations`

Список эскалированных запросов.

**Доступ:** `Admin`, `Dispatcher` (старший).

**Успех (200):** список запросов с `IsEscalated = true`, с полями `escalatedAt`, `slaDeadline`, `overdueMinutes`.

### 10.2 `POST /api/escalations/check`

Ручной запуск проверки эскалаций (для отладки; в production — фоновый job).

**Доступ:** `Admin`.

**Успех (200):** `{ "checked": 42, "escalated": 3 }`.

---

## 11. Управление пользователями (Admin)

### 11.1 `GET /api/users`

Список пользователей.

**Доступ:** `Admin`.

### 11.2 `POST /api/users`

Создание пользователя.

**Доступ:** `Admin`.

**Body:**
```json
{
  "email": "doctor2@hospital-1.ru",
  "fullName": "Петров Пётр",
  "phone": "+7 (900) 123-45-67",
  "role": "Doctor",
  "hospitalId": "...",
  "initialPassword": "TempPass123!"
}
```

**Успех (201):** объект пользователя (без `passwordHash`).

### 11.3 `PATCH /api/users/{id}`

Обновление (без смены пароля).

**Доступ:** `Admin`.

### 11.4 `POST /api/users/{id}/reset-password`

Сброс пароля администратором.

**Доступ:** `Admin`.

**Успех (200):** `{ "temporaryPassword": "..." }`.

---

## 12. Аудит (Admin)

### 12.1 `GET /api/audit`

Просмотр аудит-лога.

**Доступ:** `Admin`.

**Query:** `?entityType=BloodRequest&entityId=...&action=StatusChanged&from=2024-10-01&to=2024-10-31&page=1`

**Успех (200):** пагинированный список записей аудита.

---

## 13. Дашборд и аналитика

### 13.1 `GET /api/dashboard/summary`

Сводные метрики.

**Доступ:** `Admin`, `Dispatcher`.

**Успех (200):**
```json
{
  "activeRequests": 12,
  "avgFulfillmentMinutes": 34,
  "fulfillmentRateLast7Days": 0.92,
  "escalatedCount": 2,
  "stockByBloodGroup": {
    "O-": 5, "O+": 18, "A-": 3, "A+": 22,
    "B-": 2, "B+": 15, "AB-": 1, "AB+": 7
  }
}
```

### 13.2 `GET /api/dashboard/requests-over-time`

Данные для графика — запросы по часам за период.

**Query:** `?from=...&to=...&granularity=hour`

**Успех (200):** массив `{ "timestamp": "...", "count": N }`.

---

## 14. Служебные

### 14.1 `GET /health`

Проверка работоспособности.

**Доступ:** публичный.

**Успех (200):**
```json
{ "status": "Healthy", "checks": { "database": "Healthy", "telegram": "Degraded" } }
```

### 14.2 `GET /api/version`

Версия API.

**Успех (200):** `{ "version": "1.0.0", "commit": "..." }`.

---

## 15. Матрица доступа (полная)

Легенда: ✔ — доступ разрешён; — (пусто) — доступ запрещён.

| Endpoint | Public | Admin | Dispatcher | Doctor | Courier |
|---|---|---|---|---|---|
| **Аутентификация (§1)** | | | | | |
| POST /api/auth/login | ✔ |  |  |  |  |
| POST /api/auth/refresh | ✔ |  |  |  |  |
| POST /api/auth/logout |  | ✔ | ✔ | ✔ | ✔ |
| **Справочники (§2)** | | | | | |
| GET /api/reference/roles |  | ✔ |  |  |  |
| GET /api/reference/compatibility |  | ✔ | ✔ | ✔ | ✔ |
| GET /api/reference/sla |  | ✔ | ✔ |  |  |
| **Больницы (§3)** | | | | | |
| GET /api/hospitals |  | ✔ | ✔ | ✔ | ✔ |
| POST /api/hospitals |  | ✔ |  |  |  |
| PATCH /api/hospitals/{id} |  | ✔ |  |  |  |
| DELETE /api/hospitals/{id} |  | ✔ |  |  |  |
| **Банки крови (§4)** | | | | | |
| GET /api/blood-banks |  | ✔ | ✔ | ✔ |  |
| POST /api/blood-banks |  | ✔ |  |  |  |
| PATCH /api/blood-banks/{id} |  | ✔ |  |  |  |
| DELETE /api/blood-banks/{id} |  | ✔ |  |  |  |
| GET /api/blood-banks/{id}/units |  | ✔ | ✔ |  |  |
| POST /api/blood-banks/{id}/units |  | ✔ | ✔ |  |  |
| POST /api/blood-units/{id}/release |  | ✔ | ✔ |  |  |
| POST /api/blood-units/{id}/discard |  | ✔ | ✔ |  |  |
| **Доноры (§5)** | | | | | |
| GET /api/donors |  | ✔ | ✔ |  |  |
| POST /api/donors |  | ✔ | ✔ |  |  |
| GET /api/donors/{id} |  | ✔ | ✔ |  |  |
| **UC-01 Запросы (§6)** | | | | | |
| POST /api/blood-requests |  |  |  | ✔ |  |
| GET /api/blood-requests |  | ✔ | ✔ | ✔ |  |
| GET /api/blood-requests/{id} |  | ✔ | ✔ | ✔ |  |
| POST /api/blood-requests/{id}/cancel |  | ✔ |  | ✔ |  |
| **UC-02 Подбор (§7)** | | | | | |
| POST /api/blood-requests/{id}/rematch |  | ✔ | ✔ |  |  |
| GET /api/blood-requests/{id}/candidates |  |  | ✔ |  |  |
| **UC-03 Доставка (§8)** | | | | | |
| POST /api/blood-requests/{id}/reservations/confirm |  |  | ✔ |  |  |
| POST /api/deliveries/{id}/assign-courier |  |  | ✔ |  |  |
| POST /api/deliveries/{id}/courier/accept |  |  |  |  | ✔ |
| POST /api/deliveries/{id}/courier/deliver |  |  |  |  | ✔ |
| POST /api/deliveries/{id}/hospital/receive |  |  |  | ✔ |  |
| POST /api/deliveries/{id}/courier/fail |  |  |  |  | ✔ |
| **UC-04 Уведомления (§9)** | | | | | |
| GET /api/notifications |  | ✔ | ✔ | ✔ | ✔ |
| PATCH /api/notifications/{id}/read |  | ✔ | ✔ | ✔ | ✔ |
| POST /api/users/me/telegram/link |  | ✔ | ✔ | ✔ | ✔ |
| POST /api/telegram/webhook | ✔ |  |  |  |  |
| **UC-05 Эскалация (§10)** | | | | | |
| GET /api/escalations |  | ✔ | ✔ |  |  |
| POST /api/escalations/check |  | ✔ |  |  |  |
| **Пользователи (§11)** | | | | | |
| GET /api/users |  | ✔ |  |  |  |
| POST /api/users |  | ✔ |  |  |  |
| PATCH /api/users/{id} |  | ✔ |  |  |  |
| POST /api/users/{id}/reset-password |  | ✔ |  |  |  |
| **Аудит (§12)** | | | | | |
| GET /api/audit |  | ✔ |  |  |  |
| **Дашборд (§13)** | | | | | |
| GET /api/dashboard/summary |  | ✔ | ✔ |  |  |
| GET /api/dashboard/requests-over-time |  | ✔ | ✔ |  |  |
| **Служебные (§14)** | | | | | |
| GET /health | ✔ |  |  |  |  |
| GET /api/version | ✔ |  |  |  |  |

### Примечания к матрице

1. **Doctor** видит только запросы своей больницы (`HospitalId` из токена). Проверка — на уровне сервиса, не только роли.
2. **Dispatcher** видит только данные своего банка (`BloodBankId` из токена).
3. **Courier** не имеет доступа к общим спискам — только к своим доставкам через отдельный фильтр `?assignedToMe=true`.
4. **POST /api/auth/logout** требует валидный access-токен, чтобы идентифицировать, чей refresh отзывается.
5. **Telegram webhook** — публичный, но защищён секретным заголовком `X-Telegram-Bot-Api-Secret-Token`.

---

## 16. Трассировка на сценарии

| Use case | Эндпоинты |
|---|---|
| UC-01 Создание запроса | §6.1, §6.2, §6.3, §6.4 |
| UC-02 Подбор | §6.1 (автоматически), §7.1, §7.2 |
| UC-03 Доставка | §8.1 – §8.6, §4.3, §4.4 |
| UC-04 Уведомления | §9.1 – §9.4 |
| UC-05 Эскалация | §10.1, §10.2 |

---

## 17. Что НЕ покрыто в MVP (документируется для защиты)

- **WebSocket / SignalR** — real-time обновления. В MVP — polling с интервалом 15 сек; в roadmap — SignalR.
- **Версионирование API** — в MVP URL без версии; в roadmap — `/api/v2/...`.
- **Rate limiting** — в MVP отсутствует; в roadmap — ASP.NET middleware.
- **Загрузка файлов** — в MVP отсутствует; в roadmap — S3-совместимое хранилище.
- **Публичный API для внешних систем** — в roadmap.
- **Мультиязычность** — только русский в MVP.