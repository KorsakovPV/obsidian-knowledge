---
project: comet-backend
created: 2026-08-05
updated: 2026-12-22
tags: [project, devops, security, k8s, ci, secrets]
---

# DevOps Secrets and Deploy

#project #devops #security

Дорожная карта ротации секретов ЛКМ (Кометы) и статусы для согласования с ДИБ. Основная задача — [DFDEV-3508](https://btask.beeline.ru/browse/DFDEV-3508). Реестр комплектов и результаты аудита ведутся в [DFDEV-2271](https://btask.beeline.ru/browse/DFDEV-2271) и [DFDEV-3246](https://btask.beeline.ru/browse/DFDEV-3246).

Связано с [[Architecture]], [[Stand Testing 2026-08-05]], [[Approval Debug Mode]] и [[Restore Customers-T on Test Stand]].

## Два этапа

1. Перенести текущие значения в Kubernetes Secrets. В ConfigMap оставить URL, имена учёток и другие публичные настройки. Проверить, что очередной деплой берёт значения из Secrets и интеграции сохраняют работоспособность. Перенос отслеживается в [MR !202](https://gitlab.datafort.ru/dev/comet-backend/-/merge_requests/202).
2. Выпустить новые значения у владельцев доступа, обновить Secrets и переключить потребителей в порядке из таблиц. Проверить интеграции и подтвердить отзыв старых доступов, где это предусмотрено. Для ДИБ фиксировать комплект, контур, ответственного, время переключения, результат проверки и статус отзыва.

У ЛКМ шесть инстансов. Одинаковый namespace в ORS и Gateway относится к разным кластерам. Перед работой сверять оба параметра.

| Контур | Кластер | Namespace |
| --- | --- | --- |
| TEST ORS | `k8s-dev` | `comet-backend-test` |
| TEST Gateway | `k8s-apigateway` | `comet-backend-test` |
| STAGE ORS | `k8s-dev` | `comet-backend-stage` |
| STAGE Gateway | `k8s-apigateway` | `comet-backend-stage` |
| PROD ORS | `k8s-dev` | `comet-backend` |
| PROD Gateway | `k8s-apigateway` | `comet-backend` |

Проверенные release-конфигурации читают общие настройки из `comet-backend-config` и `comet-backend-secrets` через `envFrom`. Пароль PostgreSQL и ключ outbox подключаются отдельными ссылками. Поды получают значения из Secret в переменные окружения при запуске. Запись в Secret и подхват новым контейнером отмечаются отдельно. В пользовательских kubeconfig для Gateway проверка прав на чтение и обновление этих Secrets выявила ограничения. Обновления там выполняет DevOps.

## 1. Можем полностью сами

| Доступ | Статус и следующий шаг |
| --- | --- |
| `APP_SENTRY_DSN` | **Перенесён, ротация не нужна.** В использованном формате DSN содержит публичный ключ отправки событий. На STAGE ORS значение уже было в Secret и совпало с копией в ConfigMap. Если публичный DSN остался в старых ветках, его можно убрать при синхронизации конфигураций. |
| `BITRIX_WEBHOOK` | **Заменён**, по подтверждению команды. Хранится в `comet-backend-secrets`. В реестре ДИБ фиксируем факт замены и статус отзыва прежнего доступа. |

## 2. Можем сами с доработкой кода или созданием учётки

| Доступ | Статус и следующий шаг |
| --- | --- |
| `CUSTOMERS_PASSWORD` | **Customers проверен на всех 6 стендах. Осталось отозвать старые учётки.** Учётки `svc-lkm-test-customers`, `svc-lkm-stage-customers` и `svc-lkm-prod-customers` созданы синхронно на `customers-t.datafort.ru` и `customers.datafort.ru`. У каждой учётки один и тот же пароль на обоих хостах, по подтверждению Павла. Комета использует тестовую и стейджовую учётки на `customers-t.datafort.ru`, продовую — на `customers.datafort.ru`. Для каждой среды логин общий у ORS и Gateway. Переключение логинов описано в [MR !238](https://gitlab.datafort.ru/dev/comet-backend/-/merge_requests/238). 17 декабря в 19:17 МСК поиск, карточка клиента, договоры и контакты вернули `200` на всех шести инстансах. |
| `ORDER_PROCESSING_X_API_KEY` | **Выполнено**, по информации Павла. В ОП добавлена поддержка отдельного ключа Кометы. Новый ключ размещён в Kubernetes Secrets ОП и Кометы. Статус отзыва прежнего общего ключа фиксируется отдельно. |

## 3. Можем сами с участием DevOps

| Доступ | Статус и следующий шаг |
| --- | --- |
| `APPROVAL_WORKFLOW_OUTBOX_ENCRYPTION_KEY` | **Замена в Kubernetes Secrets выполнена на всех 6 стендах.** На трёх ORS запись и значение проверены скриптом. На трёх Gateway замена выполнена DevOps по информации команды. Подхват ключа подами и отправку нового письма проверяем отдельно после перезапуска стендов по очереди. Очередь не ждём. При необходимости перезапускаем только согласования, для которых письмо со старым токеном не ушло. |
| `KEYCLOAK_CLIENT_SECRET` | **Полностью заменён на всех 6 стендах**, по подтверждению Павла. Для TEST, STAGE и PROD заведены отдельные клиенты `comet-backend-test-api`, `comet-backend-stage-api` и `comet-backend-prod-api` в realm `datafort`. У каждого клиента собственные секрет и аудитория. Публичные параметры для ORS и Gateway подготовлены в ветке `DFDEV-3508_2`. Факт отключения прежнего общего клиента `comet-backend-api` фиксируется отдельно. |
| Registry | **Один общий тикет на DevOps.** В проверенных проектах встречался общий доступ. DevOps определяет разбиение учёток, проверяет потребителей в GitLab CI и `ors-registry-cred` для pull, переключает их по очереди и отзывает прежний доступ после проверок публикации и скачивания образов. |
| PostgreSQL | **В плане у DevOps.** Идём TEST → STAGE → PROD. Для каждой среды DevOps сверяет, к каким экземплярам БД подключены ORS и Gateway, меняет пароль роли в PostgreSQL, обновляет `pg-key/PG_PASSWORD`, перезапускает потребителей Кометы и проверяет новые подключения. `POSTGRES_PASSWORD` используется при инициализации PostgreSQL. Для существующей роли пароль меняют в самой БД. |

Для outbox используется Fernet-ключ в `approval-workflow-key/OUTBOX_ENCRYPTION_KEY`. Неотправленные письма со старыми зашифрованными токенами могут перейти в отменённые доставки с `InvalidEncryptedToken` после подхвата нового ключа. Подтверждение по уже отправленной ссылке продолжает работать, пока действителен токен согласования. Ключ Fernet уже имеет текстовое представление URL-safe Base64. Если ключ записывают через поле Kubernetes `data`, Kubernetes дополнительно ожидает обычный Base64 от текста ключа. В `stringData` используют сам текст ключа.

## 4. Подключаем владельцев доступа

| Доступ | Статус и следующий шаг |
| --- | --- |
| `CLASSIFICATOR_PASSWORD` | **Новые учётки заказаны.** После выдачи проверяем на TEST вход через `/api/ldap_login/` и Keycloak, членство в нужной группе и рабочие операции. Затем обновляем `CLASSIFICATOR_USERNAME` в ConfigMap и `CLASSIFICATOR_PASSWORD` в Kubernetes Secret, переключаем стенды и проверяем интеграцию. |
| `IMAP_PASSWORD`, `SMTP_PASSWORD` | **Ротированы**, по подтверждению Павла. Проверку отправки письма согласования и обработки ответа фиксируем отдельно. |
| `S3_ACCESS_KEY`, `S3_SECRET_KEY` | **В плане у владельца MinIO.** Для Кометы выпускаем одну новую пару и меняем обе переменные вместе. Переключаем инстансы по очереди, проверяем загрузку и скачивание в используемых бакетах. После проверки последнего инстанса владелец MinIO отзывает старую пару. |

## Customers на TEST Gateway

При диагностике сбоя запрос из Кометы дошёл до Customers. Customers ответил `401`, наружу Комета вернула `502`. По информации команды, прямой ручной запрос с паролем, скопированным из окружения пода, проходит. Причина расхождения подтверждена: один хвостовой `LF` в `CUSTOMERS_PASSWORD`. События можно сверить в [Sentry, issue 115168](https://sentry.datafort.ru/organizations/sentry/issues/115168/).

Прямой GET отдельным Python-процессом из API-пода `comet-backend-deployment-54c77fc5c9-ln4d7` через клиент Кометы также вернул `401` (X-Request-ID `b4ef1e08-b2dd-4c6d-abf9-7700229ae9bd`). Это воспроизводит отказ внутри pod без входящего запроса к API Кометы. Проверка конфигурации в том же поде подтвердила хост `customers-t.datafort.ru` и логин `svc-lkm-test-customers`. Пароль из настроек совпадает с `CUSTOMERS_PASSWORD` из окружения, содержит `LF` и пробельный символ по краю. После удаления одного хвостового `LF` только для повторного GET тот же клиент из того же пода получил от Customers `200`. Это подтвердило причину `401` на TEST-GW. Для устранения причины согласовано обновление `comet-backend-secrets/CUSTOMERS_PASSWORD` и перезапуск API-пода. Диагностический запрос Kubernetes Secret и поды не менял.

Повторная проверка 17 декабря в 19:00 МСК подтвердила восстановление поиска через API Кометы. Вход и поиск вернули `200` на TEST-GW и TEST-ORS. По запросу `search=тест` оба стенда вернули по 15 клиентов. X-Request-ID поиска на TEST-GW — `985d0c3d-0e4e-4989-9384-80837a1fbf97`, на TEST-ORS — `585a9bb4-206e-4176-acc9-362226f5b721`. Точный способ исправления Secret и статус его ротации этой проверкой не устанавливались.

Полная проверка 17 декабря в 19:04 МСК подтвердила вход и healthcheck на всех шести инстансах с API `0.2.91`. Поиск через Customers вернул `200` и 15 клиентов на обоих TEST. На STAGE ORS, STAGE Gateway, PROD ORS и PROD Gateway поиск вернул `502` после `401` от Customers. В Sentry события Gateway соответствовали запросам проверки, в них были ожидаемые логины STAGE и PROD. Наличие хвостового `LF` на четырёх проблемных инстансах не проверено. [STAGE](https://sentry.datafort.ru/organizations/sentry/issues/115170/) · [PROD](https://sentry.datafort.ru/organizations/sentry/issues/115171/)

Повторная проверка 17 декабря в 19:15 МСК подтвердила восстановление поиска на обоих STAGE и обоих PROD. Все шесть инстансов вернули `200` для healthcheck, входа и поиска `search=тест`. Каждый поиск вернул 15 клиентов. Расширенная проверка 17 декабря в 19:17 МСК подтвердила четыре сценария чтения через API Кометы на всех шести стендах. Поиск `search=тест` нашёл по 15 клиентов. Карточка в каждом случае вернула UUID из запроса. Отдельные GET договоров и контактов вернули `200` и непустые списки.

| Среда | Карточка, ORS / Gateway | Договоры, ORS / Gateway | Контакты, ORS / Gateway |
| --- | --- | --- | --- |
| TEST | `200` / `200` | 5 / 5 | 1 / 1 |
| STAGE | `200` / `200` | 5 / 5 | 1 / 1 |
| PROD | `200` / `200` | 1 / 1 | 61 / 61 |

На PROD для проверки непустого списка договоров использовался другой клиент из поисковой выдачи. Проверка завершена на всех шести стендах. Осталось отозвать старые учётки Customers.

Поиск `GET /api/v1/customers/client/search?search=тест` в Комете вызывает `GET /api/v1/clients?search=тест` в Customers. При импорте модуля `app/cruds/customers/base.py` Комета строит заголовок Basic из настроек и сохраняет HTTP-клиент. В манифесте TEST-GW `customers-t.datafort.ru` привязан через `hostAliases`, поэтому запросы из пода и с ВМ могут идти разными маршрутами. Для одинакового логина пароли на обоих хостах совпадают, поэтому расхождение в паролях между тестовым и продовым Customers исключено по данным создания учёток.

Проверка ниже отправляет один GET из API-пода через HTTP-клиент Кометы в отдельном процессе. Она выводит логин, показывает, совпадает ли пароль в настройках с окружением, есть ли пробельные символы по краям, какие хосты прошёл запрос и был ли на каждом шаге заголовок авторизации. Значение пароля, заголовок и тело ответа не выводятся.

```bash
kubectl --kubeconfig ./kubeconfig_comet-backend_test_gw_14_04_2027.yaml \
  -n comet-backend-test exec -i deployment/comet-backend-deployment \
  -c comet-backend -- python - <<'PY'
import asyncio
import os
import socket

import httpx

from app.core.config import settings
from app.cruds.customers.base import customers_client


async def main():
    password = os.environ["CUSTOMERS_PASSWORD"]
    host = settings.customers.base_url.host
    print("Пароль из настроек совпадает с env:",
          settings.customers.password.get_secret_value() == password)
    print("Пробельные символы по краям:", password != password.strip())
    print("Хост:", host)
    print("Логин:", settings.customers.username)
    try:
        print("IP в поде:", sorted({
            entry[4][0] for entry in socket.getaddrinfo(host, 443)
        }))
    except socket.gaierror:
        print("IP в поде: имя не разрешилось")

    async with customers_client.client as client:
        try:
            response = await client.get("api/v1/clients", params={"search": "тест"})
        except httpx.RequestError as error:
            print("Ошибка HTTP-клиента:", type(error).__name__)
            return
        for step in [*response.history, response]:
            print(step.status_code, step.request.url.host,
                  "Authorization присутствует:", "authorization" in step.request.headers)


asyncio.run(main())
PY
```

- `401` из пода — сравнить тот же путь, логин, адрес назначения и редиректы с успешным ручным запросом. Если найден лишний перевод строки, проверить способ записи Secret. Для поля `data` используют `printf '%s' "$password" | base64 -w0`. Опция `-w0` отключает переносы в результате кодирования, а `printf '%s'` сохраняет исходное значение без добавления перевода строки.
- `200` из пода при `502` через Комету — повторить входящий поиск и сверить `X-Request-ID` с логом или событием Sentry. Проверить, какой под и образ обработал запрос, а затем какой ответ пришёл от Customers. Новый Python-процесс проверяет текущие настройки в выбранном поде. Для состояния запущенного Uvicorn источником остаются трассировка и логи этого запроса.

## Предварительная проверка деплоя

В августе 2026 тестовый деплой завершился ошибкой `CreateContainerConfigError`: новый под ссылался на отсутствующий `approval-workflow-key`. С одной репликой и стратегией `Recreate` прежний под уже был остановлен. Работу восстановило создание Secret.

Сейчас `k8s/pipelines/deploy.sh` до применения манифестов проверяет общие Secrets, пароль БД, доступ к registry и ключ outbox, если на него ссылается workload. Пустой `APP_SENTRY_DSN` допустим и отключает отправку событий. Secret заранее заполняет владелец доступа или DevOps. API-джоба применяет ConfigMap и манифест, ждёт rollout, затем запускает `alembic upgrade head`. Worker и scheduler проходят отдельную проверку rollout.
