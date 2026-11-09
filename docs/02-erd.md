# ERD — Диаграмма сущностей MediRoute

Документ содержит принципиальную ERD-диаграмму системы,
описание каждой сущности, каталог связей и обоснование
ключевых проектных решений.

**Автор документа:** Гурра Язан (системный / бизнес-аналитик).
**Технический ревьюер:** Альабуд Иван (backend / database engineer).
**Согласовано с командой:** Жаухари Сами.

---

## 1. Диаграмма (Mermaid)
> Тема диаграммы: neutral (для корректного рендеринга на тёмных темах)
```mermaid
%%{init: {'theme':'neutral', 'themeVariables': { 'fontSize': '13px', 'fontFamily': 'Segoe UI, sans-serif' }}}%%
erDiagram
    User ||--o{ Notification : "получает"
    User ||--o{ AuditLog : "совершает"
    User }o--|| Role : "имеет"
    User }o--o| Hospital : "работает в"
    User }o--o| BloodBank : "работает в"

    Hospital ||--o{ BloodRequest : "создаёт"
    Hospital ||--o{ User : "сотрудники"
    Hospital ||--o{ Delivery : "получает доставки"

    BloodBank ||--o{ BloodUnit : "хранит"
    BloodBank ||--o{ User : "сотрудники"
    BloodBank ||--o{ Courier : "имеет"

    Donor ||--o{ BloodUnit : "сдал"

    BloodRequest }o--|| Hospital : "запрошен от"
    BloodRequest ||--o{ BloodUnitReservation : "содержит"
    BloodRequest ||--o{ Delivery : "обслуживается"

    BloodUnit }o--|| BloodBank : "принадлежит"
    BloodUnit }o--|| Donor : "получена от"
    BloodUnit ||--o{ BloodUnitReservation : "зарезервирована в"
    BloodUnit }o--|| BloodCompatibility : "совместима по"

    BloodUnitReservation }o--|| BloodUnit : "ссылается на"
    BloodUnitReservation }o--|| BloodRequest : "для запроса"

    Delivery }o--|| BloodRequest : "обслуживает"
    Delivery }o--|| Courier : "выполняет"
    Delivery }o--|| Hospital : "доставляет в"

    Courier }o--|| BloodBank : "привязан к"

    Notification }o--|| User : "адресовано"
    Notification }o--o| BloodRequest : "связано с"
    Notification }o--o| Delivery : "связано с"

    AuditLog }o--|| User : "автор"
    AuditLog }o--o| BloodRequest : "объект"
    AuditLog }o--o| Delivery : "объект"

    Role ||--o{ User : "назначается"

    User {
        uuid Id PK
        string Email UK
        string PasswordHash
        string FullName
        string Phone
        uuid RoleId FK
        uuid HospitalId FK "nullable"
        uuid BloodBankId FK "nullable"
        string TelegramChatId "nullable"
        bool IsActive
        datetime CreatedAt
        datetime UpdatedAt
    }

    Role {
        uuid Id PK
        string Name UK "Admin, Dispatcher, Doctor, Courier"
        string Description
    }

    Hospital {
        uuid Id PK
        string Name
        string Address
        decimal Latitude
        decimal Longitude
        string ContactPhone
        bool IsActive
        datetime CreatedAt
    }

    BloodBank {
        uuid Id PK
        string Name
        string Address
        decimal Latitude
        decimal Longitude
        string ContactPhone
        bool IsActive
        datetime CreatedAt
    }

    Donor {
        uuid Id PK
        string AnonymizedCode UK "например DON-2024-00001"
        string BloodGroup
        string RhFactor
        date DateOfBirth
        decimal WeightKg
        datetime LastDonationAt "nullable"
        int TotalDonations
        string ContactPreference "email, phone, none"
        bool IsActive
        datetime CreatedAt
    }

    BloodUnit {
        uuid Id PK
        uuid BloodBankId FK
        uuid DonorId FK
        string BloodGroup
        string RhFactor
        string Component "whole, erythrocytes, plasma, platelets, cryoprecipitate"
        datetime CollectedAt
        datetime ExpiresAt
        string Status "Available, Reserved, InTransit, Used, Discarded, Expired"
        string StorageLocation
        uuid BloodCompatibilityId FK
    }

    BloodCompatibility {
        uuid Id PK
        string DonorGroup
        string DonorRh
        string RecipientGroup
        string RecipientRh
        bool IsCompatible
    }

    BloodRequest {
        uuid Id PK
        uuid HospitalId FK
        uuid RequestedByUserId FK
        string BloodGroup
        string RhFactor
        int RequestedUnits
        int FulfilledUnits
        string Urgency "planned, urgent, emergency"
        string ClinicalReason
        string Status "Pending, PartiallyAvailable, NoStockAvailable, Fulfilled, Cancelled"
        datetime CreatedAt
        datetime SlaDeadline
        bool IsEscalated
        datetime EscalatedAt "nullable"
    }

    BloodUnitReservation {
        uuid Id PK
        uuid BloodUnitId FK
        uuid BloodRequestId FK
        string Status "Proposed, Confirmed, Rejected, Cancelled"
        datetime ProposedAt
        datetime ConfirmedAt "nullable"
    }

    Courier {
        uuid Id PK
        uuid BloodBankId FK
        string FullName
        string Phone
        string VehicleType
        string Status "Available, Busy, Offline"
        bool IsActive
    }

    Delivery {
        uuid Id PK
        uuid BloodRequestId FK
        uuid CourierId FK "nullable при создании"
        uuid HospitalId FK
        uuid SourceBloodBankId FK
        int SequenceNumber "1, 2, ... для multi-source"
        string Status "AwaitingCourier, InTransit, Delivered, Received, Failed"
        datetime AssignedAt
        datetime PickedUpAt "nullable"
        datetime DeliveredAt "nullable"
        datetime ReceivedAt "nullable"
        string FailureReason "nullable"
    }

    Notification {
        uuid Id PK
        uuid UserId FK
        string Type "Info, Warning, Escalation"
        string Title
        string Message
        string Channel "Email, Telegram, InApp"
        string Status "Pending, Sent, Failed"
        uuid RelatedRequestId FK "nullable"
        uuid RelatedDeliveryId FK "nullable"
        datetime CreatedAt
        datetime SentAt "nullable"
        string FailureReason "nullable"
    }

    AuditLog {
        uuid Id PK
        uuid UserId FK
        string EntityType "BloodRequest, Delivery, BloodUnit, etc."
        uuid EntityId
        string Action "Created, StatusChanged, Assigned, Escalated"
        string OldValue "jsonb nullable"
        string NewValue "jsonb nullable"
        datetime OccurredAt
    }
```

---

## 2. Каталог сущностей

### 2.1 `User` — пользователь системы

**Назначение:** единая учётная запись для всех участников — администраторов, диспетчеров, медицинских работников, курьеров.

**Ключевые атрибуты:**
- `Email` — уникальный логин
- `PasswordHash` — BCrypt-хеш
- `RoleId` — внешний ключ на `Role`
- `HospitalId` / `BloodBankId` — привязка к организации (одна из двух, обе nullable)
- `TelegramChatId` — для интеграции с Telegram-ботом (nullable)

**Бизнес-правила:**
- `Email` уникален (UNIQUE constraint)
- Пользователь с ролью `Doctor` **обязан** иметь `HospitalId`
- Пользователь с ролью `Dispatcher` **обязан** иметь `BloodBankId`
- Пользователь с ролью `Courier` **обязан** иметь `BloodBankId` и связанную запись в `Courier`
- Пользователь с ролью `Admin` может не иметь ни того, ни другого

---

### 2.2 `Role` — роль пользователя

**Назначение:** справочник ролей для RBAC.

**Значения (seed-данные):** `Admin`, `Dispatcher`, `Doctor`, `Courier`

**Обоснование «таблица, а не enum»:** RBAC требует динамического назначения ролей; таблица позволяет добавлять роли и разрешения без перекомпиляции, а также является объектом реального мира.

---

### 2.3 `Hospital` — больница

**Назначение:** медицинское учреждение, которое запрашивает кровь.

**Ключевые атрибуты:**
- `Latitude` / `Longitude` — для расчёта расстояния
- `IsActive` — «мягкое удаление»

**Бизнес-правила:**
- Больница с `IsActive = false` не может создавать запросы
- Координаты обязательны

---

### 2.4 `BloodBank` — банк крови

**Назначение:** учреждение, которое хранит единицы крови и организует доставку.

**Бизнес-правила:**
- Только активный банк участвует в автоматическом подборе

---

### 2.5 `Donor` — донор

**Назначение:** источник единиц крови. Персональные данные (ФИО, точная дата) **анонимизируются** — в системе хранится `AnonymizedCode`.

**Ключевые атрибуты:**
- `AnonymizedCode` — уникальный код вида `DON-2024-00001`
- `BloodGroup` + `RhFactor` — группа и резус донора
- `DateOfBirth` — для проверки возрастного критерия (18–65)
- `WeightKg` — критерий допуска (≥ 50 кг)
- `LastDonationAt` — для отслеживания интервала между сдачами
- `TotalDonations` — счётчик для программы лояльности

**Бизнес-правила:**
- `DateOfBirth` даёт возраст 18–65 на момент сдачи
- `WeightKg >= 50`
- Между сдачами — не менее 60 дней (стандарт ВОЗ для цельной крови)
- `AnonymizedCode` никогда не разворачивается в PII внутри MediRoute

**Обоснование появления сущности:** донор — объект реального мира; его сдача порождает `BloodUnit`, что делает связь трассируемой.

---

### 2.6 `BloodUnit` — единица крови

**Назначение:** конкретная физическая единица (пакет), прослеживаемая на всём жизненном цикле.

**Ключевые атрибуты:**
- `BloodGroup` + `RhFactor`
- `Component` — `whole`, `erythrocytes`, `plasma`, `platelets`, `cryoprecipitate`
- `CollectedAt` / `ExpiresAt`
- `Status`
- `DonorId` — FK на донора (анонимизированная трассировка)

**Срок годности по компонентам:**
| Component | Срок годности |
|---|---|
| `whole` | 42 дня |
| `erythrocytes` | 35 дней |
| `plasma` | 12 месяцев (замороженная) |
| `platelets` | 5 дней |
| `cryoprecipitate` | 12 месяцев (замороженная) |

**Жизненный цикл:** `Available → Reserved → InTransit → Used`, альтернативы: `Discarded`, `Expired`.

**Бизнес-правила:**
- Просроченная единица не может быть зарезервирована
- `Component` определяет срок годности при создании записи

---

### 2.7 `BloodCompatibility` — справочник совместимости

**Назначение:** формальное описание правил переливания.

**Ключевые атрибуты:**
- `DonorGroup` / `DonorRh` / `RecipientGroup` / `RecipientRh`
- `IsCompatible` — булев флаг (32 записи)

**Бизнес-правила:**
- Универсальный донор: `O-`
- Универсальный реципиент: `AB+`
- Заполняется миграцией, редактируется только администратором

---

### 2.8 `BloodRequest` — запрос на кровь

**Назначение:** заявка от больницы на определённое количество единиц.

**Ключевые атрибуты:**
- `RequestedUnits` / `FulfilledUnits`
- `Urgency` → влияет на SLA
- `SlaDeadline` — `CreatedAt + SLA(Urgency)`
- `IsEscalated` / `EscalatedAt`

**SLA (MVP):** planned — 24 ч; urgent — 4 ч; emergency — 60 мин.

**Жизненный цикл:** `Pending → PartiallyAvailable → Fulfilled` (успех); `NoStockAvailable`, `Cancelled` (альтернативы).

**Бизнес-правила:**
- `RequestedUnits >= 1`
- `ClinicalReason` обязателен для `emergency`
- `FulfilledUnits <= RequestedUnits`
- `Fulfilled`/`Cancelled` не участвуют в эскалации

---

### 2.9 `BloodUnitReservation` — резервация единицы под запрос

**Назначение:** связь с собственной бизнес-логикой.

**Жизненный цикл:** `Proposed → Confirmed → …`, альтернативы `Rejected`, `Cancelled`.

**Бизнес-правила:**
- У `Available`-единицы — только одна активная резервация
- При подтверждении одной — остальные `Proposed` по тому же запросу → `Rejected`

---

### 2.10 `Courier` — курьер

**Назначение:** физическое лицо, доставляющее единицы из банка в больницу.

**Бизнес-правила:**
- Привязан к одному банку (MVP)
- `Busy` — не получает новых заданий

---

### 2.11 `Delivery` — доставка

**Назначение:** задание на доставку единиц из банка в больницу.

**Изменение относительно MVP-1:** теперь `BloodRequest` ↔ `Delivery` — **1:M**. Запрос может потребовать доставки из нескольких банков (например, если нельзя набрать нужное количество в одном).

**Ключевые атрибуты:**
- `SequenceNumber` — порядковый номер доставки для этого запроса (1, 2, …)
- `SourceBloodBankId` — из какого банка идёт доставка
- Жизненный цикл и временные метки

**Жизненный цикл:** `AwaitingCourier → InTransit → Delivered → Received`, альтернатива `Failed`.

**Бизнес-правила:**
- `SequenceNumber` уникален в рамках одного `BloodRequestId` (UNIQUE constraint)
- При `Failed` запрос в целом остаётся активным; если все доставки `Failed` — повторный подбор
- `Received` — итоговый статус успешной доставки

---

### 2.12 `Notification` — уведомление

**Назначение:** сообщение пользователю по одному из каналов.

**Жизненный цикл:** `Pending → Sent | Failed`.

**Бизнес-правила:**
- Без настроенных каналов → `InApp`
- 3 попытки с задержкой (1 / 5 / 15 мин), затем `Failed`
- Ошибка одного канала не блокирует другой

---

### 2.13 `AuditLog` — журнал действий

**Назначение:** неизменяемый лог значимых операций.

**Бизнес-правила:**
- Только INSERT
- Пишется из доменных событий
- Не содержит PII

---

## 3. Каталог связей

| # | От | К | Тип | FK | Обоснование |
|---|---|---|---|---|---|
| 1 | User | Role | M:1 | `User.RoleId` | Одна роль на пользователя |
| 2 | User | Hospital | M:1 (nullable) | `User.HospitalId` | Сотрудник больницы |
| 3 | User | BloodBank | M:1 (nullable) | `User.BloodBankId` | Сотрудник банка |
| 4 | Hospital | BloodRequest | 1:M | `BloodRequest.HospitalId` | Больница создаёт запросы |
| 5 | BloodBank | BloodUnit | 1:M | `BloodUnit.BloodBankId` | Банк хранит единицы |
| 6 | BloodBank | Courier | 1:M | `Courier.BloodBankId` | Курьер привязан к банку |
| 7 | **Donor** | **BloodUnit** | **1:M** | **`BloodUnit.DonorId`** | **Донор сдал единицу** |
| 8 | BloodCompatibility | BloodUnit | 1:M | `BloodUnit.BloodCompatibilityId` | Правило совместимости |
| 9 | BloodRequest | BloodUnitReservation | 1:M | `BloodUnitReservation.BloodRequestId` | Запрос содержит резервации |
| 10 | BloodUnit | BloodUnitReservation | 1:M | `BloodUnitReservation.BloodUnitId` | Единица резервируется |
| 11 | **BloodRequest** | **Delivery** | **1:M** | **`Delivery.BloodRequestId`** | **Multi-source delivery** |
| 12 | Courier | Delivery | 1:M | `Delivery.CourierId` | Курьер выполняет доставки |
| 13 | Hospital | Delivery | 1:M | `Delivery.HospitalId` | Доставка в больницу |
| 14 | BloodBank | Delivery | 1:M | `Delivery.SourceBloodBankId` | Источник доставки |
| 15 | User | Notification | 1:M | `Notification.UserId` | Пользователь получает уведомления |
| 16 | User | AuditLog | 1:M | `AuditLog.UserId` | Пользователь совершает действия |
| 17 | BloodRequest | Notification | 1:M (nullable) | `Notification.RelatedRequestId` | Уведомление о запросе |
| 18 | Delivery | Notification | 1:M (nullable) | `Notification.RelatedDeliveryId` | Уведомление о доставке |
| 19 | BloodRequest | AuditLog | 1:M (nullable) | `AuditLog.EntityId` (полиморфная) | Лог запроса |
| 20 | Delivery | AuditLog | 1:M (nullable) | `AuditLog.EntityId` (полиморфная) | Лог доставки |

---

## 4. Ключевые проектные решения

### 4.1 Почему `BloodUnitReservation` — отдельная сущность

Связь `BloodRequest ↔ BloodUnit` не является чистой M:N. У неё есть собственное состояние (`Proposed`, `Confirmed`, …) и временные метки. Это классический случай, когда связная таблица превращается в самостоятельную сущность. С точки зрения ООП — это объект-ассоциация.

### 4.2 Почему `BloodCompatibility` — таблица, а не enum

Правила переливания — это бизнес-данные, а не логика. Их источник — медицинские стандарты, которые могут обновляться. Таблица позволяет обновлять правила через миграцию без перекомпиляции кода.

### 4.3 Почему `Delivery` теперь 1:M (а не 1:1)

**Проблема:** запрос может потребовать единиц из нескольких банков (например, редкая группа, которой нет в нужном количестве ни в одном банке).

**Решение:** `Delivery` имеет `SequenceNumber` в рамках `BloodRequestId`. Если диспетчер резервирует единицы из двух банков — создаются две доставки с `SequenceNumber` 1 и 2. Запрос получает статус `Fulfilled`, когда сумма полученных единиц по всем доставкам достигает `RequestedUnits`.

**Плюсы:** поддержка реального бизнес-сценария, снижение риска на Q/A.

**Минусы:** усложнение агрегации статуса запроса — на уровне сервиса нужно пересчитывать сумму.

### 4.4 Почему `Donor` — отдельная сущность

Донор — объект реального мира с собственными атрибутами (возраст, группа, интервал сдач). Анонимизация персональных данных — требование безопасности; в системе хранится `AnonymizedCode`, а не ФИО.

**Ответ на возможный вопрос про PII:** «мы разделяем слой донорства и слой управления кровью. Донорские данные живут в отдельной системе; MediRoute получает только анонимизированный код и медицинские атрибуты (группа, резус, дата сдачи)».

### 4.5 Почему `AuditLog` полиморфный

Аудит покрывает десятки сущностей. FK на каждую — десятки nullable-полей. Полиморфная связь (`EntityType` + `EntityId`) — стандартный компромисс, используемый в большинстве промышленных систем.

### 4.6 Почему у `User` две nullable FK

Явные FK дают лучшую производительность и читаемость; инвариант «ровно одна в зависимости от роли» проверяется на уровне сервисов с тестами.

---

## 5. Трассировка сценариев на сущности

| Use case | Основные сущности |
|---|---|
| UC-01 Создание запроса | `BloodRequest`, `Hospital`, `User`, `AuditLog` |
| UC-02 Подбор | `BloodUnit`, `BloodCompatibility`, `BloodBank`, `BloodUnitReservation` |
| UC-03 Доставка | `BloodUnitReservation`, `BloodUnit`, `Delivery`, `Courier` |
| UC-04 Уведомления | `Notification`, `User` |
| UC-05 Эскалация | `BloodRequest`, `Notification`, `AuditLog` |

---

## 6. Итог

- **13 сущностей** (добавлен `Donor`), из них **11 объектов реального мира**
  (`User`, `Hospital`, `BloodBank`, `Donor`, `BloodUnit`, `Courier`,
  `BloodRequest`, `Delivery`, `Notification`, `Role`, `BloodCompatibility`)
- **20 связей** с явной кардинальностью
- **Multi-source delivery** поддержан через `Delivery.SequenceNumber`
- **Справочники** — `Role`, `BloodCompatibility` (seed)
- **Аудит** — полиморфный, без потери информации