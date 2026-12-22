---
project: comet-backend
created: 2026-12-22
tags: [project, architecture, integration, keycloak]
---

# Комета и Keycloak

#project

[[Overview]] · [[Architecture#Аутентификация|Архитектура аутентификации]] · [[API]]

```mermaid
sequenceDiagram
    participant Web as Браузер ЛКМ
    participant Comet as Комета · API
    participant Redis as Redis
    participant KC as Keycloak

    Note over Web,KC: Вход
    Web->>Comet: POST /auth/login
    Comet->>KC: Логин и пароль · grant_type=password
    KC-->>Comet: Access-токен и refresh-токен при наличии
    Comet->>Redis: Сохранить токены
    Comet-->>Web: HttpOnly cookie comet_session

    Note over Web,KC: Защищённый запрос
    Web->>Comet: Запрос с comet_session
    Comet->>Redis: Прочитать сессию
    Redis-->>Comet: Токены сессии
    Note over Comet: Проверяет access-токен
    opt Access-токен истёк, refresh-токен доступен
        Comet->>KC: grant_type=refresh_token
        KC-->>Comet: Обновлённые токены
        Comet->>Redis: Обновить сессию
    end
    Note over Comet: Загружает профиль<br/>и права ЛКМ из БД
    Comet-->>Web: Ответ

    Note over Web,KC: Выход из ЛКМ
    Web->>Comet: POST /auth/logout
    Comet->>Redis: Удалить сессию
    Comet-->>Web: Очистить comet_session

    Note over Web,KC: Поиск сотрудников для добавления в ЛКМ
    Web->>Comet: GET /lkm/users/search
    opt Нужен служебный токен
        Comet->>KC: grant_type=client_credentials
        KC-->>Comet: Служебный access-токен
    end
    Comet->>KC: Поиск пользователей через Admin API
    KC-->>Comet: Найденные пользователи
    Comet-->>Web: Список с признаком already_added
```

Keycloak подтверждает личность сотрудника. Комета хранит браузерную сессию в Redis
и определяет права ЛКМ по своей базе. Пути на схеме указаны относительно `/api/v1`.

- **Браузерная сессия.** В cookie передаётся идентификатор сессии. Комета проверяет
  access-токен локально и обращается в Keycloak при обновлении. Выход завершает
  сессию Кометы через Redis.
- **Bearer-запросы.** Если cookie отсутствует, Комета проверяет токен из заголовка
  `Authorization: Bearer`. Для такого запроса обновление токена в Комете
  не выполняется.
- **Профиль ЛКМ.** При первом вызове `GET /api/v1/auth/user` Комета создаёт
  отсутствующий профиль с ролью `manager`. При проверке доступа используются роль
  и персональные права из БД Кометы.
- **Поиск сотрудников.** Ручка `GET /api/v1/lkm/users/search?q=…` требует
  `add_users`. Комета обращается к Admin API Keycloak со служебным токеном и
  сверяет результаты с локальными профилями.

Код интеграции — `app/services/auth.py`, `app/middleware/auth_middleware.py`,
`app/services/keycloak.py` и `app/services/lkm_user.py`.
