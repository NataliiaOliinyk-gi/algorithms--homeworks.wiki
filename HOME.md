Welcome to the algorithms--homeworks wiki!

# Документация Pinguin Tracker 
###### версия v_01
## Назначение и аудитория

Платформа предназначена для школ и образовательных учреждений, позволяя:
* выдавать награды и достижения ученикам,
* формировать рейтинги и лидерборды,
* управлять пользователями и ролями,
* вести аналитику и отчетность,
* контролировать подписки и тарифы.

Главная концепция: организация (школа/учреждение) является ключевой сущностью, а все пользователи, классы, предметы, награды и рейтинги связаны с конкретной организацией.

## Введение

**Базовый URL:**  https://penguin-tracker-backend/api    ( http://localhost:3001/api )  
**Формат дат:**  `ISO-8601` в UTC, например `2025-09-01T14:35:00Z`  
**Контент-тип:**  `application/json`  
**Локализация:**  Language: `en /de / ru`  

```json
 {
 "id": 50001,
 "type": "penguin_award",
 "payload": {
    "delta": 3,
    "reason": "Homework week 3",
    "subject_id": 108,
    "batch_id": 90001 
    },
 "is_read": true,
 "created_at": "2025-09-02T10:11:12Z"
 },
```

##### Пометить уведомление прочитанным:

владелец уведомления

- PUT /orgs/:orgId/notifications/:id/read

  - **Content-type:** application/json

  - **Authorization:** Bearer \<jwt\>

  - **Body:**

> {
>
> "id": 50001,
>
> "is_read": true
>
> }

- **Path / Query params:**

  - orgId - целое число

  - id - целое число

- **Backend-правила:**

  - orgId из пути должен совпадать с org в JWT  
    (для superadmin - любой org)

  - Организация orgId существует и status IN ('active','pending')

- **Validation**:

  - Frontend:

<!-- -->

- orgId - /^\[1-9\]\d{0,9}\$/ - в path, обязательно

  - id - /^\[1-9\]\d{0,9}\$/ - в path, обязательно

  <!-- -->

  - Backend:

    - orgId - /^\[1-9\]\d{0,9}\$/ - в path, обязательно, число

    - id - /^\[1-9\]\d{0,9}\$/ - в path, обязательно

  <!-- -->

  - **Responses**:

    - **200 OK**