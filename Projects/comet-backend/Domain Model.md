---
project: comet-backend
created: 2026-06-25
updated: 2026-12-16
tags: [project, domain, database, sqlalchemy]
---

# Domain Model

#project

Доменная модель [[Overview|comet-backend]]. ORM-модели — в `app/models/`, общий `Base`,
PostgreSQL. Ниже основные таблицы и связи. Бизнес-смысл сущностей см. в [[Overview]],
процессы — в [[Architecture]].

`FolderModel` из [[DFDEV-3145 План реализации]] и `DealItemModel` из
[[DFDEV-3148 План реализации]] добавлены локально. `DealModel.folder_id` обязателен.
`OfferModel.deal_id` остаётся владельцем оффера; одна строка `DealItem` может
ссылаться на оффер, принадлежащий более ранней сделке той же папки.

## Связи (кратко)

```
Folder 1───* Deal 1───* Approval (версии; ровно одна is_current)
               ├──* ApprovalStage ──* ApprovalStageToken ──* ApprovalStageNotification ──* Delivery
               │                   └─* ApprovalStageDecisionRequest / ApprovalStageMutationRequest
               ├──* ApprovalStageEvent   (ordered audit по sequence)
               ├──* OfferImplementation  (по одному на offer одобренного snapshot)
               ├──* DealItem *───1 Offer 1───0..1 OfferOrder  (заказ в ОП)
               ├──* Offer  (сделка-владелец)
               ├──0..1 DealPresale
               └──* DealAttachment

PreTariff 1───* PreTariffComment
          1───* PreTariffAttachment

ClientPrice            (цены клиента)
LkmUser / LkmRole / LkmPermission  (ролевая модель ЛКМ)
```

Согласование живёт только на уровне сделки: offer-level связь `Offer 0..1 Approval` и
служебные таблицы cutover удалены миграцией
`2026_08_06_..._drop_legacy_approval_contract.py`.

## Folder — `folder`

Одна папка для каждой старой сделки после миграции. Новая папка создаётся в одной
транзакции с первой сделкой. Поля `client_id`, nullable `contract_id`/`contract_type`,
nullable `pair_folder_id`, `is_closed`, nullable `closed_by_user_id`/`closed_at`.
При переводе из теста в коммерческую эксплуатацию `deal_iteration_approval.py` создаёт или использует парную папку. Обработка изменений может закрыть папку после завершения обслуживания.

### Подключение цепочки ОП

`order_installation` хранит уникальный `installation_id`, `client_id`, `source_order_id`, `current_order_id` и ссылку на `folder_id`. Исходный и текущий заказы могут различаться. Порядок подключения описан в [[API]].

## Deal — `deal`

Коммерческое предложение (сделка).

- `folder_id` → `folder` обязателен; `client_id`, `contract_id?`, `region_id` — UUID заказчика / договора / региона.
  `contract_id` проставляется при создании сделки и после этого не меняется:
  передан фронтом — сделка коммерческая, не передан — подставляется тестовый
  (`TST*`) договор клиента. Тип договора **не хранится**, он вычисляется по номеру
  договора из customers (см. [[Deal Contract Selection]]).
- `prev_deal_id` связывает последовательные сделки. `source_approved_deal_id` указывает на согласованную сделку-источник. `is_open_draft` и `is_order_source` различают текущий черновик и исходную сделку из ОП.
- `title`, `description?`, `customer_task`, `discount_justification` и `internal_recommendation`. В полях `proposal_*` хранятся получатель, срок действия, расчётный период, условия оплаты, дата начала оказания услуг и индивидуальные условия.
- Для Битрикс24 хранятся `bitrix_deal_id`, `bitrix_company_id`, обязательные `bitrix_city_id` и `bitrix_segment_id`. Пара `external_crm` и `external_crm_deal_id` описывает внешнюю CRM.
- `working_manager_id` указывает на рабочего менеджера. `kp_ready_approval_hash` связывает готовность КП с конкретным состоянием сделки.
- `seller` — организатор продаж, enum `Seller`: `datafort` | `vimpelcom`.
- `staffers_contractor`, `staffers_customer`, `staffers_partner_customer` —
  списки UUID сотрудников. Правила выбора и источники описаны в [[Контакты сделки]].
- `number` — порядковый номер сделки; `deal_date`, `created_by`, `updated_by?`.
- `manager_id?` → `lkm_users` — доверенный ответственный менеджер. Для новой сделки
  назначается текущему LKM-пользователю; legacy-строки заполняются только при
  однозначном совпадении `created_by` с email или AD-login пользователя.
- `last_changed_by_user_id?` → `lkm_users`, `last_changed_at?` — доверенные автор и
  время последнего пользовательского изменения. Обе ссылки nullable и используют
  `ON DELETE SET NULL`; строковые `created_by`/`updated_by` остаются display-fallback,
  но не участвуют в `scope=my`.
- Связи: `offers` (собственные офферы), `items` (состав через `DealItem`),
  `attachments`, `approvals`, `manager`,
  `last_changed_by_user`.

Список `GET /deals` использует отдельный облегчённый контракт, а не полную ORM-модель.
`client_title`/`client_inn`, объект менеджера, `last_change` и агрегат `summary`
вычисляются при чтении. `summary.total_orders_count` считает офферы с локальной связью
`offer_order`, а `summary.total_recurring_with_vat` складывает recurring-компоненты
flat rate и usage based без one time. Подробнее —
[[DFDEV-2561 Список сделок — рабочее место менеджера]].

## DealPresale — `deal_presale`

На сделку допускается одна запись с уникальным `deal_id`. В ней раздельно хранятся создатель, пригласивший сотрудник, назначенный Pre-Sale и прежние участники (`previous_user_ids`). Состояния — `requested`, `compensating`, `assigned`, `handed_off`, `failed`. При передаче сохраняются `finished_at`, `handoff_bitrix_stage` и `handoff_subject_hash`. Условия передачи и доступ к изменению цен описаны в [[Architecture]] и [[Цены и согласование КП]].

## Offer — `offer`

Оффер: один продукт = один бланк заказа. Принадлежит сделке-владельцу, но может
входить в состав последующих сделок через `DealItem`.

- `product_id` (int) — продукт/услуга; `deal_id` → `deal`.
- `technical_parameters` (JSONB), `tariffs` (JSONB) — тех. параметры и тарифы бланка заказа.
  Строка тарифа содержит `pk`, `quantity`, `group_code`, при необходимости `pre_tariff_id`, цену продажи `price` и цену клиента `partner_client_price`. Сервер может вычислить вторую цену по первой с учётом продавца. Поля `base_price`, `base_price_source` и `discount_percent` допускают `null`, в частности у SOR в режиме `price_levels`.
- `source_order_snapshot` хранит исходный состав импортированного заказа. При расчёте роста количества используется `tariffs` из этого снимка или из исходного оффера.
- Авторитетную шкалу GPL/L1–L3 сервер получает из классификатора. L4 определяется расчётом. Применённые значения фиксируются в версии согласования. См. [[Цены и согласование КП]].
- `created_by`, `updated_by?`.
- Связи: `deal`, `order` (0..1, `OfferOrder`). Offer-level связи с `approval` больше
  нет — согласование принадлежит сделке.
- КП-фаза оффера (`in_progress` / `formed` / `approval` / `approved` / `returned`)
  **не хранится**: вычисляется из состояния оффера и текущей версии согласования
  сделки — см. [[Offer Order Status]].
- `special_conditions?` — nullable особые условия КП; передаются без преобразований
  в создаваемый заказ ОП.

## DealItem — `deal_item`

Строка состава конкретной сделки: `deal_id`, `offer_id`, nullable `prev_offer_id`,
`change_type` и nullable реквизиты расформирования/перевода (`billing_stop_date`,
`staffer_ids`, `signatory_ids`, `target_contract_id`, `target_contract_number`).
Уникальна пара `(deal_id, offer_id)`; ссылки на офферы защищены FK с `ON DELETE RESTRICT`.
Миграция DFDEV-3148 создала по строке `new` для каждого существующего оффера.
`prev_offer_id` связывает новый оффер с предыдущим при изменении услуги; отдельного
`service_chain_id` нет. Для подключённой цепочки используются `installation_id` и `source_order_id`. Дата технической готовности хранится в `date_of_technological_readiness_of_services`. События строки записываются в `deal_item_event`. Команды изменения, перевода, расформирования и отмены перечислены в [[API]].

## Approval — `approval`

Процесс согласования сделки: владелец — `deal_id`, все офферы рассматриваются вместе.

- `deal_id` → `deal`.
- Версии: `version`, `is_current`, `superseded_at`, `workflow_version`
  (`1` — legacy, `2` — staged). Ограничения: `UNIQUE(deal_id, version)` и partial
  unique index по `deal_id WHERE is_current` — у сделки не больше одной текущей версии.
- Предмет согласования: `subject_snapshot` (JSONB со сделкой и всеми офферами),
  `subject_hash`, `route_context` (выбранная `discount_model`, триггеры маршрута,
  версии builder-а и `STAGE_ORDER`). Для `legacy_percent` контекст содержит максимальную
  процентную скидку и источник. Для `price_levels` расчёт сохраняется в `route_context.pricing` и `subject_snapshot.pricing`. Версия блока — 2. В `tariffs[]` указаны GPL, L1–L3, защита, PPL, сравниваемая цена, `previous_quantity`, `quantity_increased`, `personal_price_applied`, `is_sor`, `required_level` и `strict_without_levels`. Сводные `has_sor`, `has_discount`, `required_level` и `strict_without_levels` позволяют объяснить выбор стадий всего КП. У строгого маршрута без шкалы может отсутствовать номер уровня.
- `route_context.kp_attachment_id` закрепляет файл КП для уведомлений. Явное `null` означает отсутствие вложения. В старых версиях ключ может отсутствовать.
- `status` (`ApprovalStatus`):
  `draft` | `pending` | `blocked` | `answered` | `canceled` | `not_required`.
- `decision?` (`ApprovalDecision`): `approve` | `reject`; `decision_comment?`.
- `blocked_permission?`, `blocked_at?` — стадия, для которой не нашёлся согласующий.
- `requested_at?`, `requested_by_user_id?` → `lkm_users` — когда и кем сделка отправлена
  на согласование (событие `started` создаётся системой и actor не содержит), `decided_at?`.
- `reason_type` (`ApprovalReasonType`): `discount` | `product_rule` — legacy scalar-причина;
  полный набор причин лежит в `route_context`.
- `source` (`ApprovalSource`): `email` | `auto_related_deals` | `auto_rule`.
- Legacy-полей offer-level workflow (`offer_id`, `approvers`, `email_token`,
  `email_token_expires_at`) больше нет — сняты contract-фазой Ticket 15. Строки старых
  согласований остались и читаются через `GET /deals/{deal_id}/approvals`.
- Связи: `stages` (сортировка по `position`), `events` (сортировка по `sequence`).
- Маршрут строится либо по максимальной процентной скидке (`legacy_percent`), либо по
  наиболее строгому требованию по всем позициям (`price_levels`, L1–L4, скидка без шкалы и SOR).
  Особые условия любого offer независимо добавляют обязательную цепочку
  `product_owner → lawyer`; предтариф независимо требует финансового директора.
- После `start` snapshot неизменяем; повторное согласование создаёт следующую version,
  предыдущая помечается `is_current=false`.

## ApprovalStage — `approval_stages`

Явная стадия последовательного согласования.

- `approval_id` → `approval`, `stage_code` (`ApprovalStageCode`):
  `presale` | `lead` | `sales_director` | `finance_director` | `product_owner` | `lawyer` | `validate_bz`.
- `position` — порядковый номер стадии внутри approval; `required_permission` — permission,
  необходимая для закрытия стадии.
- `status` (`ApprovalStageStatus`): `waiting` | `pending` | `approved` | `rejected` |
  `skipped` | `canceled`.
- `is_optional` — можно ли пропустить стадию; mandatory-стадии нельзя skip даже с правом.
- `scope_product_ids` (JSONB) — продукты, вызвавшие включение стадии. Заполняется только
  у `product_owner` и фиксируется вместе с маршрутом: активация происходит позже, и
  повторный вывод причины дал бы другой состав получателей. Пусто — стадия к продукту
  не привязана.
- `assigned_user_id?` → `lkm_users`, `assigned_email?` — заполняются только для
  единоличной стадии; у групповой остаются `NULL`, получатели считаются по
  `required_permission`.
- `requested_at?`, `due_at?` (SLA стадии), `decided_at?`, `decision?`, `decision_comment?`.
- `skipped_by_user_id?` → `lkm_users`, `skipped_at?`, `skip_reason?`.
- Собственных token-полей у стадии нет: токен живёт в `approval_stage_tokens`.
- Ограничения: уникальны `(approval_id, position)` и `(approval_id, stage_code)`;
  partial unique index по `approval_id WHERE status = 'pending'` не допускает две
  активные стадии в одном процессе.

## ApprovalStageToken — `approval_stage_tokens`

История bearer token стадии: `stage_id`, уникальный `token_hash`, `issued_at`,
`expires_at`, `used_at`, `invalidated_at`. Raw token в БД не хранится. Старые записи
сохраняются для идемпотентной обработки повторных ответов.

## ApprovalStageNotification — `approval_stage_notifications`

Одна логическая notification generation: `stage_id`, `token_id`, immutable payload
snapshot и временно encrypted raw token.

## ApprovalStageNotificationDelivery — `approval_stage_notification_deliveries`

Получатели transactional outbox: `notification_id`, recipient user/email, delivery
status (`pending/sent/failed/canceled`), attempts, `next_attempt_at`, `sent_at`,
`last_error`. Уникальна пара `(notification_id, canonical_recipient_email)`. Для group
stage несколько delivery rows относятся к одной notification/stage/token.

Помимо доставки писем таблица служит источником истории согласующего: по
`recipient_user_id` список стадий отвечает на вопрос «стадию мне присылали». Отсюда индекс
`(recipient_user_id, notification_id)`.

## ApprovalStageEvent — `approval_stage_events`

Неизменяемая ordered история переходов: `stage_id`, `approval_id`, `actor_user_id?`,
`action` (`started` | `approved` | `rejected` | `skipped` | `reassigned` | `canceled` |
`superseded` | `activation_failed` | `activation_retried`), `old_status`, `new_status`,
`reason?`, `metadata` (JSONB), `sequence`, `source` (`system` | `api` | `email`),
`source_id?`. Уникальны `(approval_id, sequence)` и — при заполненном `source_id` —
`(approval_id, stage_id, actor_user_id, source, source_id)`.

`actor_user_id` — единственное место, где хранится автор решения: у групповых стадий
`assigned_user_id` пуст всегда, поэтому список стадий согласующего отвечает по событиям на
вопрос «стадию решил я». Отсюда частичный индекс `(actor_user_id, stage_id)` по решающим
действиям. Пропуск в них не входит: его делает держатель права управления стадиями,
согласующим быть не обязанный.

## Идемпотентность команд — `approval_stage_decision_requests`, `approval_stage_mutation_requests`

Сохранённый результат API-команды в области `(stage_id, actor_user_id, idempotency_key)`:
`decision` / `action` + `payload_hash`, `result_code` и полный `response_payload`.
Повтор возвращает сохранённый ответ и не выполняет переход заново; та же строка ключа с
другим решением даёт `decision_conflict`.

## OfferImplementation — `offer_implementations`

Результат передачи одного оффера в ОП внутри одной одобренной версии согласования.

- `approval_id` → `approval`, `deal_id`, `offer_id`, `approval_version`, `subject_hash?`.
- `external_approval_id` — детерминированный UUIDv5 от пары `(approval_id, offer_id)`:
  ключ идемпотентности заказа в ОП.
- `status` принимает `pending`, `succeeded`, `failed` или `unknown`. Внутренний `source_conflict` отображается как `failed` с запретом повтора, `history_conflict` как `unknown`. Записи `superseded` исключаются из активной обработки.
- `post_started_at` отмечает начало отправки, `post_rejected` — подтверждённое отклонение. `attempts` считает попытки. В ветке `DFDEV-3254` при чтении `last_error` в [[API]] допускаются только известные сообщения Кометы. Исторические записи в базе сохранены.
- `order_id`, `order_number`, `order_status` и `succeeded_at` описывают результат. Для служебного расформирования теста при переводе есть `test_disbandment_order_id`, `test_disbandment_order_number` и `test_disbandment_order_status`. Время следующей проверки зависит от состояния. См. [[Фоновые задачи и миграции]].
- Ограничения: уникальны `(approval_id, offer_id)` и `external_approval_id`.

## OfferOrder — `offer_order`

Связь оффера с заказом во внешней системе ОП (Order Processing).

- `offer_id` → `offer`, `order_id` (UUID в ОП), `order_number`, `order_status?`.
- `synced_at?` — время сохранённой синхронизации статуса. Чтение карточки запрашивает актуальные данные у ОП. При недоступности используется сохранённый статус. Отдельная задача Taskiq обновляет `order_status` и `synced_at` при изменении статуса. Время последнего запуска задачи нельзя определять по этому полю.
- `kp_phase_code?`, `kp_phase_at?` — снимок КП-фазы оффера на момент создания заказа,
  первая точка мини-таймлайна. Хранится только код: подпись и вид выводятся при отдаче.
- Тип заказа и заголовок статуса **не хранятся**: они приходят из ОП вместе со статусом.
  Подробно — [[Offer Order Status]].

## DealAttachment — `deal_attachment`

У сделки может быть несколько файлов в S3. В таблице хранятся `deal_id`, `file_name`, `storage_key`, `content_type`, `size` и `uploaded_by`.

- `is_kp` выделяет файл коммерческого предложения. `kp_subject_hash` связывает его с составом сделки. `latest_kp` выбирает последний файл с этим признаком.
- При обновлении КП удаляются только незакреплённые старые файлы КП. Файлы, на которые ссылаются зафиксированные согласования, сохраняются. Обычные вложения не заменяются при загрузке КП.
- `can_preview` и `preview_sha256` описывают результат проверки PDF и контрольную сумму. Доступность исходного файла и возможность предпросмотра проверяются отдельно. См. [[API]] и [[KP File Versioning]].
- `attachment_group` объединяет обычные вложения по назначению. Для файла КП группа не задаётся.

## Скан оффера и история версии

- `OfferAttachmentModel` хранит ссылку на оффер, ключ объекта в S3, имя файла, SHA-256, тип, размер и автора. Удаление скана отмечается в `deleted_at`. Скан относится к офферу, файл КП относится к сделке.
- `OfferVersionHistoryModel` сохраняет `offer_id`, `product_id`, `product_line_id` и JSONB-снимок `snapshot`. Операции перехода на актуальную версию собраны в [[API]].

## PreTariff — `pre_tariff` (+ события, комментарии и вложения)

**Заявка на предтариф**: обвязка Кометы вокруг черновика тарифа, который живёт записью
классификатора. Модель заявки (CM-1, миграция `c6d7e8f9a0b1`), жизненный цикл —
переходы статусов, права, guard удаления (CM-2) — и прокси черновика в
классификатор (CM-5) реализованы ([[Тикеты: предтариф как черновик тарифа]]).

- `pre_tariff`: `status` (`draft` / `review` / `approved`, дефолт `draft`),
  `classifier_tariff_id?` (pk черновика в классификаторе), `product_id?`,
  `client_id?`, `deal_id?`, `title`, `description` (обоснование заявки),
  `price?` / `cost_price?` (`numeric(10,2)`), `quantity_params` (JSONB, дефолт `{"min": 1}`),
  `decided_by?` / `decided_at?`, `created_by`, `updated_by?`;
  связи `events`, `comments`, `attachments`.
- `pre_tariff_event`: `pre_tariff_id`, `actor`, `actor_role?`, `action`, `old_status?`,
  `new_status` — журнал по образцу `approval_stage_events`, но без `sequence`: события
  одной транзакции упорядочены тай-брейком по `id` (uuid6 монотонен по времени).
- `pre_tariff_comment`: `pre_tariff_id`, `comment`, `created_by`, `updated_by?`.
- `pre_tariff_attachment`: `pre_tariff_id`, `file_name`, `storage_key`, `content_type?`,
  `size?`, `uploaded_by?`.

Ограничения:

- `pre_tariff_status_valid` — check-constraint на три значения статуса. Литералы
  сознательно не генерируются из enum: DDL описывает то, что лежит в базе, иначе новое
  значение молча меняло бы модель без миграции.
- `pre_tariff_classifier_tariff_id_key` — partial unique index (`WHERE ... IS NOT NULL`):
  один черновик классификатора описывается одной заявкой, а пустых ссылок много —
  черновик появляется позже самой заявки.
- `client_id`/`deal_id` — UUID **без FK** (урок DFDEV-1846): удаление сделки не должно
  уносить заявку, тариф переживает сделку и может быть продан другой.

Денормализация `title`/`price`/`cost_price` — чтобы список заявок строился без похода в
классификатор построчно; источник истины по этим полям остаётся классификатор
(`numeric(10,2)` совпадает с его колонками, длина имени ограничена 255 на входе).

Создание заявки пишет событие `created` в той же транзакции — иначе история начиналась бы
с первого перехода. `approved` терминален: опубликованный тариф в черновики не возвращают.

Переходы статусов пишутся тем же запросом, что и меняет статус: строка берётся
`FOR UPDATE`, событие журнала вставляется в той же транзакции. Повтор уже выполненного
перехода событий не добавляет.

`classifier_tariff_id` с 25.08.2026 заполняется всегда: заявка заводится вместе с черновиком
тарифа, а `title`, `price` и `cost_price` денормализуются из отправленного в классификатор
payload. `approved` означает решение финдиректора, но не публикацию. Отдельный nullable
`published_at` фиксирует подтверждённую публикацию перед созданием заказа; миграция
`b1c2d3e4f5a6` заполняет его историческим `approved`-заявкам с тарифным pk. CHECK разрешает
marker только у `approved` со ссылкой на классификатор.

- `pre_tariff_read_marker`: `pre_tariff_id`, `user_email`, `last_read_at`, уникальная пара
  «заявка — читатель». Отметка «докуда дочитал»: счётчик непрочитанного у каждого свой, а
  сообщения в чате общие, поэтому хранится не признак у сообщения, а граница у читателя.
  Читатель опознаётся email — тем же, которым подписаны комментарии.

В JSONB `offer.tariffs` связанная позиция хранит строковый `pre_tariff_id`; внешний
`is_draft_tariff` не сохраняется в snapshot и перечитывается из классификатора. Привязка
оффера и экономическая правка/удаление заявки сериализованы PostgreSQL advisory-lock по UUID.
Подробнее — [[Черновик тарифа публикуется при отправке заказа]].

## ClientPrice — `client_price`

Действующая персональная цена клиента на тариф (PPL). В `price_levels` она освобождает от повторного согласования обычной скидки при цене от PPL и без роста количества. Исключения составляют L4 и SOR. Защита действует всегда, когда она включена. Примеры — в [[Цены и согласование КП]].

- `client_id`, `tariff_id`, `partner_client_price` (цена конечного клиента, `Numeric(10, 2)`), `valid_period` (`TSTZRANGE`, полуинтервал
  `[from, to)`; пустая верхняя граница — бессрочно), `source`.
- `source` (`manual` или `order`) сохраняет происхождение записи. В базе остаются прежние ручные цены. HTTP API запрещает ручное создание и требует глобального права `revoke_client_price` для снятия цены.
- `ExcludeConstraint client_price_no_overlap` не даёт периодам одной пары
  `(клиент, тариф)` пересекаться. Из-за него запись всегда обрезает соседний период и
  вставляет новый **одной транзакцией**, а пара сериализуется advisory lock — у первой
  покупки строк ещё нет, и блокировать нечего.
- `ClientPriceCrud.upsert_from_order` формирует период от покупки до ближайшей следующей записи. Без следующей записи период открыт. Повторная покупка по той же цене может продлить действующий период.

## Ролевая модель ЛКМ (LKM)

Личный кабинет менеджера: пользователи, роли, права.

- `lkm_users`: `ad_login`, `email?` (канонический delivery email писем согласования),
  `full_name`, `role` (`UserRole`:
  `manager` | `presale` | `sales_lead` | `sales_director` | `finance_director` | `opp` | `product_owner` | `lawyer` | `admin`), `first_login_at?`, `created_by_admin?`.
- Частичный уникальный индекс `uq_lkm_users_single_holder_role` ограничивает каждую из ролей `sales_director`, `finance_director` и `lawyer` одним сотрудником. Роль `opp` означает отдел поддержки продаж.
- `lkm_permissions` и `lkm_roles` содержат `codename` и `name`. Миграция `d2555b000001` добавляет `edit_kp_prices` отдельно от `create_kp`. Доступные уровни проверяются по роли, отдельных прав для каждого L1–L4 нет.
- Связки: `lkm_role_permissions` (набор прав роли), `lkm_user_permissions` (персональные права).
- `lkm_user_permissions.scope_product_line_id` — зона ответственности назначения: `NULL` даёт
  право на все продуктовые линейки, заполненный ограничивает его одной линейкой. Уникальность
  задана двумя частичными индексами: обычный ключ с nullable-колонкой не запретил бы два
  глобальных назначения, потому что NULL в Postgres не сравнивается сам с собой.
- Пермиссии/роли и наборы засеваются миграциями `..._add_lkm_permissions.py` и
  `..._bt02_roles_permissions.py`; `..._narrow_approval_roles.py` сузила наборы так, что
  постадийная `approve_kp_*` остаётся ровно у своей роли.
- Эффективные права = пермиссии роли ∪ персональные права. Полная спецификация —
  в исследовании [[LKM Role Model]]; проверка прав — в [[Architecture]].

---

Миграции схемы — Alembic (`migrations/versions/`), см. [[Architecture]].
