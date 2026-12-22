---
project: service-catalog
created: 2026-08-20
updated: 2026-11-12
tags: [project, api, django]
---

# API

#project

Схема и Swagger — `/api/docs/` (drf-spectacular). Разбор моделей и прав — в
[[Architecture]], общее описание — в [[Overview]].

Роутинг верхнего уровня (`backend/app/urls.py`):

| Префикс | Приложение | Назначение |
| --- | --- | --- |
| `/api/v2/listapi/` | `listapi` | расширяемый read-only V2 для сторонних сервисов |
| `/api/` | `classifier` | основное API классификатора (для фронта) |
| `/api/` | `changelog` | журнал изменений |
| `/api/` | `user` | текущий пользователь, права, настройки таблицы |
| `/api/listapi/` | `listapi` | read-only API для сторонних сервисов |
| `/admin/` | `app` | кастомный админ-сайт со входом через AD |

`/api/auth/login/` из CMS намеренно закрыт (`forbidden_view`).

## Аутентификация

- Токен: `POST /api/ldap_login/` — логин/пароль проверяются в AD/Keycloak
  (`LdapLoginView`, `user/utils/utils.py`), в ответ — access/refresh.
- Обновление: `POST /api/ldap_refresh/`.
- Далее — заголовок с токеном (`app/authentication.py::Authentication`) либо
  сессия Django.
- TTL токенов: `GARPIX_ACCESS_TOKEN_TTL_SECONDS = 36000`,
  `GARPIX_REFRESH_TOKEN_TTL_SECONDS = 5 дней`.
- Права на конкретные операции считаются от групп AD (см. [[Architecture#Права доступа]]).

## Внутреннее API классификатора (`/api/`)

ViewSet-ы (DRF router):

| Эндпоинт | Класс | Возможности |
| --- | --- | --- |
| `/api/tariffs/` | `TariffListViewSet` | CRUD тарифов, фильтры `TariffFilter`, сортировка по составному коду (`ConcatCodeOrderingFilter`), пагинация; `DELETE` запрещён (только псевдоудаление) |
| `/api/products/` | `ProductListViewSet` | read-only дерево продукта с группами и опубликованными тарифами; черновики исключены, кэш в Redis, экшены сброса кэша; `name__icontains` ищет подстроку названия без учёта регистра, включая архивные версии |
| `/api/products_groups/` | `ProductGroupListViewSet` | список групп продуктов |
| `/api/draft_tariffs/` | `DraftTariffViewSet` | CRUD черновиков; `POST /{pk}/publish/` публикует идемпотентно |

Повтор `POST /api/draft_tariffs/{pk}/publish/` для уже опубликованного активного тарифа
возвращает `200` с актуальной записью. Полный дубль опубликованного тарифа возвращает
`400` с `code: published_duplicate`; код является межсервисным контрактом с Кометой.
Публикация, изменение/удаление черновика и создание обычного тарифа сериализуются общей
транзакционной advisory-блокировкой; публикация дополнительно блокирует строки своей
группы составного кода в порядке `pk`.

Черновик принимает `price_levels: [{level, price}]` и
`price_protection_reason` (до 255 разрешённых символов). POST без шкалы создаёт
пустую; PATCH без поля сохраняет, `[]` очищает, `null` отклоняет. Для не-SOR
разрешены номера 1–3 без повторов, цена уровня положительна и имеет до шести
дробных знаков; заполненные уровни должны быть не выше GPL и убывать по номеру.
Изменение одной GPL перепроверяет сохранённую шкалу. `element.cost_price=null`
при выключенной защите записывает внутренний ноль и `cost_price_present=false`;
при включённой защите нужен положительный минимум. Тариф, элементы, уровни,
локации и связи записываются в одной транзакции; изменения уровней видны в
журнале и инвалидируют связанный кэш.

Чтение тарифов отдаёт `cost_price_present`, `price_protection_reason`,
`price_levels` и числовой `min_partner_price`. Отсутствие введённого минимума
обозначается маркером: старый числовой ответ `cost_price` не меняется.
При `ENFORCE_DRAFT_PRICE_LEVELS_ON_PUBLISH=true` прямая публикация не-SOR
черновика требует L1–L3; по умолчанию настройка выключена для переходного
периода. После остановки старых экземпляров сервиса запустить
`pipenv run python backend/manage.py backfill_cost_price_present` и проверить
данные перед отдельным добавлением `NOT NULL`.

Дерево продукта кэшируется под ключом `Product:v4:<generation>:<id>` на 3600
секунд. Поколение хранится в Django-кэше и меняется при его очистке; прежние
ключи больше не читаются. Ответ продукта включает `archived_at`,
`previous_version` и `product_line_id` (id корня линии). Список может содержать
архивные версии; запрос по имени возвращает активную версию. Конкретную
архивную версию можно выбрать фильтром `?id__in=<id>`. См. [[Версии продуктов]].

Справочники (`classifier/views/list_api_views.py`, `ListCreateAPIView` —
GET-список и создание без дублей, права `ViewModelPermissions`):

`/api/tariff_element/`, `/api/tariff_short/`, `/api/unit/`,
`/api/charge_type/`, `/api/service_element/`, `/api/service/`,
`/api/service_line/`, `/api/service_business/`, `/api/currency/`,
`/api/update_frequency/`, `/api/location/`.

Экшены `TariffListViewSet` (`classifier/views/tariff_view_set.py`):

| Эндпоинт | Метод | Назначение |
| --- | --- | --- |
| `/api/tariffs/query_tariff/` | POST | выборка тарифов с фильтрами в теле запроса, ответ кэшируется в Redis, `count_all` в ответе; логирование изменений выключается на время запроса |
| `/api/tariffs/delete/` | POST, DELETE | псевдоудаление массивом `pk` |
| `/api/tariffs/to_archive/` | PUT, PATCH | архивирование массивом `pk` |
| `/api/tariffs/<pk>/set_related_tariffs/` | PUT, PATCH | задать связанные тарифы |
| `/api/tariffs/<pk>/related_tariffs/` | GET | дерево связанных тарифов |
| `/api/tariffs/<pk>/flat_related_tariffs/` | GET | плоский список связанных тарифов |

Экшены `ProductListViewSet`: `DELETE /api/products/<product_id>/drop_cache` и
`DELETE /api/products/drop_cache` — сброс кэша одного продукта или всех.

Дополнительно:

- `/api/filter/` (`FilterView`) — наборы значений для фильтров таблицы фронта.
- `/api/excel/` (`ExcelView`, GET и POST) — выгрузка Excel с учётом фильтров и
  пользовательских настроек таблицы; датафрейм собирается pandas, права —
  `IsInADGroupPermission`.
- `POST /api/tariff-price-levels/import/` — импорт цен уровней 1–3 из XLSX
  по составному коду тарифа. Доступен вошедшим пользователям из списка email
  во вьюхе; повторная загрузка обновляет изменившиеся цены сразу, без даты
  начала действия. Пустые ячейки оставляют сохранённые значения.
- `/api/logs/` (`LogView`) — журнал изменений, только чтение, пагинация,
  фильтры по модели/автору/дате.

### Контракт создания тарифа

`POST /api/tariffs/` принимает вложенный payload:

- собственные поля тарифа — `title`, `code`, `start_at`, `end_at`, `comment`,
  `access_period`, `is_price_protected`;
- `element` — элемент тарификации: единица, тип потребления, `price`,
  `cost_price`, валюта, частота обновления, `flat_rate`;
- `service` — ветка услуги: элемент услуги → услуга → линейка → линия бизнеса,
  каждая со своим кодом (создаётся каскадным `get_or_create`);
- `locations` и `related_tariffs` — массивами ключей.

Тот же контракт собирает фронт классификатора (`service-catalog-front`,
сериализатор формы `AddOrUpdateServiceModal` / `AddUpdateTariff`). Правила
валидации, версионирования и неизменяемых полей — в
[[Architecture#Правила создания и изменения тарифа]].

### Валидации при записи тарифа

`classifier/serializers/tariff_serializer.py::TariffSerializer`:
`validate()` проверяет логику цен и дат, `check_concated_code_unchanged` —
неизменность составного кода при обновлении, `check_service_line_unchaged` —
что не подменили линию услуг. Связанные тарифы и локации проставляются через
`Tariff.set_related_tariffs()` и `set_locations()` с асинхронным логированием.

## Внешнее API для сторонних сервисов (`/api/listapi/`)

Только чтение, `IsAuthenticated`. `GET /api/listapi/` отдаёт список доступных
путей.

| Эндпоинт | Методы |
| --- | --- |
| `/api/listapi/tariffs/`, `/tariffs/<pk>/` | list, retrieve |
| `/api/listapi/query_tariff/` | GET и POST — выборка тарифов по набору условий (POST для длинных запросов) |
| `/api/listapi/tariff_element/`, `/tariff_short/`, `/unit/`, `/charge_type/` | list, retrieve |
| `/api/listapi/service/`, `/service_element/`, `/service_line/`, `/service_business/` | list, retrieve |
| `/api/listapi/resource_mapping/` | list |
| `/api/listapi/tariff_to_resources/` | list |
| `/api/listapi/tariff_to_resources/by_tariff_id/<tariff_id>/` | ресурсы конкретного тарифа |

Именно этот префикс используют соседние сервисы (order-processing,
comet-backend), поэтому его контракт менять осторожно.

## API V2 с уровнями цен

V2 наследует существующие view-классы и не меняет ответы V1. В каждый тариф
добавлено read-only поле `price_levels`, упорядоченное по `level`:

```json
{
  "price_levels": [
    {"level": 1, "price": "900.00"}
  ]
}
```

Если уровней нет, поле содержит пустой список. Остальные поля тарифа сохраняют
прежний формат.

| Эндпоинт | Методы |
| --- | --- |
| `/api/v2/listapi/tariffs/` | GET — внешний список тарифов |
| `/api/v2/tariffs/<tariff_pk>/price-levels/` | GET, POST — список и создание уровня опубликованного тарифа |
| `/api/v2/tariffs/<tariff_pk>/price-levels/<level>/` | GET, PUT, PATCH, DELETE — отдельный уровень |

Новые V2-ручки добавляются в отдельный `listapi/urls_v2.py` по мере появления
новых версий контрактов. Detail, `query_tariff` и дерево продуктов доступны
через V1; V1-ответы тарифов также содержат `price_levels` благодаря общему
сериализатору.

## API пользователя (`/api/`)

| Эндпоинт | Назначение |
| --- | --- |
| `GET /api/userdata/` | данные текущего пользователя и его права для фронта |
| `POST /api/table_settings/` | сохранить настройку таблицы |
| `DELETE /api/delete_setting/<pk>` | удалить свою настройку (проверка владельца) |
| `POST /api/ldap_login/`, `POST /api/ldap_refresh/` | токены |
| `GET /api/send_test_error_to_sentry/` | проверка интеграции с Sentry |

## Форматы

Заданы в `REST_FRAMEWORK` (`app/settings.py`): пагинация
`PageNumberPagination` с `PAGE_SIZE = 10`, даты — `%d.%m.%Y`, дата-время —
`%d.%m.%YT%H:%M%z`.

## Кто потребляет API

- **comet-backend** (`app/services/classifier.py`) ходит в
  `/api/products/`, `/api/products_groups/`, `/api/listapi/query_tariff/`,
  авторизуется через `/api/ldap_login/` и `/api/ldap_refresh/`.
- **order-processing** (`app/helpers/service_catalog.py`, переменная
  `SERVICE_CATALOG_BASE_URL`) ходит POST-ом в `/api/tariffs/query_tariff/`
  и разбирает дерево `tariff → service_element → service → line → line_business`.

Поэтому контракты `query_tariff`, `/api/products/` и всего `/api/listapi/`
менять осторожно — это внешние потребители.
