---
spec: seller
path: /v3/posting/fbs/unfulfilled/list
method: POST
operation_id: PostingAPI_GetFbsPostingUnfulfilledList
tags: [FBS]
deprecated: true
---

# POST /v3/posting/fbs/unfulfilled/list

**operationId:** `PostingAPI_GetFbsPostingUnfulfilledList`  
**Теги:** FBS  
**Статус:** устарел (deprecated)

**Список необработанных отправлений**

С 31 августа 2026 года метод будет отключён. Переключитесь на /v4/posting/fbs/unfulfilled/list . Возвращает список необработанных отправлений за указанный период времени — он должен быть не больше одного года. Возможные статусы отправлений: - `awaiting_registration` — ожидает регистрации, - `acceptance_in_progress` — идёт приёмка, - `awaiting_approve` — ожидает подтверждения, - `awaiting_packaging` — ожидает упаковки, - `awaiting_deliver` — ожидает отгрузки, - `arbitration` — арбитраж, - `client_arbitration` — клиентский арбитраж доставки, - `delivering` — доставляется, - `driver_pickup` — у …

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `postingv3GetFbsPostingUnfulfilledListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| dir | string |  | Направление сортировки: - `asc` — по возрастанию, - `desc` — по убыванию. |
| filter.cutoff_from | string (date-time) | да | Фильтр по времени, до которого продавцу нужно собрать заказ. Начало периода. Формат: YYYY-MM-DDThh:mm:ss.mcsZ. Пример: 2020-03-18T07:34:50.359Z. |
| filter.cutoff_to | string (date-time) | да | Фильтр по времени, до которого продавцу нужно собрать заказ. Конец периода. Формат: YYYY-MM-DDThh:mm:ss.mcsZ. Пример: 2020-03-18T07:34:50.359Z. |
| filter.delivering_date_from | string (date-time) |  | Минимальная дата передачи отправления в доставку. |
| filter.delivering_date_to | string (date-time) |  | Максимальная дата передачи отправления в доставку. |
| filter.delivery_method_id | array<integer> |  | Идентификатор способа доставки. Можно получить с помощью метода [/v1/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodList). |
| filter.is_quantum | boolean |  | Укажите `true`, чтобы получить только отправления квантов. По умолчанию — `false`, в ответе придут все отправления. |
| filter.last_changed_status_date.from | string (date-time) |  | Дата начала периода. |
| filter.last_changed_status_date.to | string (date-time) |  | Дата окончания периода. |
| filter.provider_id | array<integer> |  | Идентификатор службы доставки. Можно получить с помощью метода [/v1/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodList). |
| filter.status | string |  | Статус отправления: - `acceptance_in_progress` — идёт приёмка, - `awaiting_approve` — ожидает подтверждения, - `awaiting_packaging` — ожидает упаковки, - `awaiting_registration` — ожидает регистрации, - `awaiting_deliver` — ожидает отгрузки, - `arbitration` — арбитраж, - `client_arbitration` — клиентский арбитраж доставки, - `delivering` — доставляется, - `driver_pickup` — у водителя, - `not_accepted` — не принят на сортировочном центре. |
| filter.warehouse_id | array<integer> |  | Идентификатор склада. Можно получить с помощью метода [/v1/warehouse/list](#operation/WarehouseAPI_WarehouseList). |
| limit | integer (int64) | да | Количество значений в ответе: - максимум — 1000, - минимум — 1. |
| offset | integer (int64) | да | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. |
| with.analytics_data | boolean |  | Добавить в ответ данные аналитики. |
| with.barcodes | boolean |  | Добавить в ответ штрихкоды отправления. |
| with.financial_data | boolean |  | Добавить в ответ финансовые данные. |
| with.legal_info | boolean |  | Добавить в ответ юридическую информацию. |
| with.translit | boolean |  | Выполнить транслитерацию возвращаемых значений. |

## Ответы

### 200 — Список необработанных отправлений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.count | integer (int64) |  | Счётчик элементов в ответе. |
| result.postings | array<v3FbsPosting> |  | Список отправлений и подробная информация по каждому. |
| result.postings[].addressee | object (v3AddresseeFbsLists) |  |  |
| result.postings[].analytics_data | object (v3FbsPostingAnalyticsData) |  |  |
| result.postings[].available_actions | array<string> |  | Доступные действия и информация об отправлении: - `arbitration` — открыть спор; - `awaiting_delivery` — перевести в статус «Ожидает отгрузки»; - `can_create_chat` — начать чат с покупателем; - `cancel` — отменить отправление; - `click_track_number` — просмотреть по трек-номеру историю изменения статусов в личном кабинете; - `customer_phone_available` — телефон покупателя; - `has_weight_products` — весовые товары в отправлении; - `hide_region_and_city` — скрыть регион и город покупателя в отчёте; - `invoice_get` — получить информацию из счёта-фактуры; - `invoice_send` — создать счёт-фактуру; -… |
| result.postings[].barcodes | object (v3Barcodes) |  |  |
| result.postings[].cancellation | object (v3Cancellation) |  |  |
| result.postings[].customer | object (v3CustomerFbsLists) |  |  |
| result.postings[].container | object (posting.v4.PostingFbsListResponse.Postings.Container) |  |  |
| result.postings[].container_sort_type | string |  | Тип сортировки грузоместа: - `SORT` — сортируемый; - `NON-SORT` — несортируемый. |
| result.postings[].delivering_date | string (date-time) |  | Дата передачи отправления в доставку. |
| result.postings[].delivery_method | object (v3DeliveryMethod) |  |  |
| result.postings[].destination_place_id | integer (int64) |  | Идентификатор склада назначения. |
| result.postings[].destination_place_name | string |  | Название склада назначения. |
| result.postings[].financial_data | object (v3PostingFinancialData) |  |  |
| result.postings[].in_process_at | string (date-time) |  | Дата и время начала обработки отправления. |
| result.postings[].is_express | boolean |  | Если использовалась быстрая доставка Ozon Express — `true`. |
| result.postings[].is_multibox | boolean |  | Признак, что в отправлении есть многокоробочный товар и нужно передать количество коробок для него: - `true` — до сборки передайте количество коробок через метод [/v3/posting/multiboxqty/set](#operation/PostingAPI_PostingMultiBoxQtySetV3). - `false` — отправление собрано с указанием количества коробок в параметре `multi_box_qty` или в отправлении нет многокоробочного товара. |
| result.postings[].is_presortable | boolean |  | `true`, если отгрузка с предсортировкой. |
| result.postings[].integration_type_flow | string |  | Процесс обработки отправления: - `ozon` — доставка силами Ozon; - `aggregator` — доставка внешней службой, Ozon регистрирует заказ; - `non_integrated` — доставка силами продавца; - `3pl_tracking` — доставка внешней службой, продавец регистрирует заказ; - `hybrid` — гибридная интеграция; - `hybrid_aggregator` — гибридная интеграция с доставкой внешней службой, Ozon регистрирует заказ; - `hybrid_non_integrated` — гибридная интеграция с доставкой силами продавца; - `hybrid_3pl_tracking` — гибридная интеграция с доставкой внешней службой, продавец регистрирует заказ; - `click_and_collect` — брони… |
| result.postings[].legal_info | object (v2FboSinglePostingLegalInfo) |  |  |
| result.postings[].multi_box_qty | integer (int32) |  | Количество коробок, в которые упакован товар. |
| result.postings[].optional | object (v3FbsPostingDetailOptional) |  |  |
| result.postings[].order_id | integer (int64) |  | Идентификатор заказа, к которому относится отправление. |
| result.postings[].order_number | string |  | Номер заказа, к которому относится отправление. |
| result.postings[].parent_posting_number | string |  | Номер родительского отправления, в результате разделения которого появилось текущее. |
| result.postings[].pickup_code_verified_at | string (date-time) |  | Дата и время успешной валидации кода курьера. Чтобы проверить код курьера, воспользуйтесь методом [/v1/posting/fbs/pick-up-code/verify](#operation/PostingAPI_PostingFBSPickupCodeVerify). |
| result.postings[].posting_number | string |  | Номер отправления. |
| result.postings[].products | array<v3FbsPostingProduct> |  | Список товаров в отправлении. |
| result.postings[].prr_option | string |  | Код услуги погрузочно-разгрузочных работ: - `lift` — подъём на лифте. - `stairs` — подъём по лестнице. - `none` — покупатель отказался от услуги, поднимать товары не нужно. - `delivery_default` — доставка включена в стоимость, по условиям оферты нужно доставить товар на этаж. Параметр актуален для КГТ-отправлений с доставкой силами продавца или интегрированной службой. |
| result.postings[].quantum_id | integer (int64) |  | Идентификатор эконом-товара. |
| result.postings[].require_blr_traceable_attrs | boolean |  | `true`, если нужно заполнить атрибуты прослеживаемости. |
| result.postings[].requirements | object (v3FbsPostingRequirementsV3) |  |  |
| result.postings[].shipment_date | string (date-time) |  | Дата и время, до которой необходимо собрать отправление. Показываем рекомендованное время отгрузки. По истечении этого времени начнёт применяться новый тариф, информацию о нём уточняйте в поле `tariffication`. |
| result.postings[].shipment_date_without_delay | string (date-time) |  | Дата и время отгрузки без просрочки. |
| result.postings[].sorting_center | object (posting.v3.FbsPosting.SortingCenter) |  |  |
| result.postings[].status | string |  | Статус отправления: - `acceptance_in_progress` — идёт приёмка, - `arbitration` — арбитраж, - `awaiting_approve` — ожидает подтверждения, - `awaiting_deliver` — ожидает отгрузки, - `awaiting_packaging` — ожидает упаковки, - `awaiting_registration` — ожидает регистрации, - `awaiting_verification` — создано, - `cancelled` — отменено, - `cancelled_from_split_pending` — отменён из-за разделения отправления, - `client_arbitration` — клиентский арбитраж доставки, - `delivering` — доставляется, - `driver_pickup` — у водителя, - `not_accepted` — не принят на сортировочном центре, |
| result.postings[].substatus | string |  | Подстатус отправления: - `posting_acceptance_in_progress` — идёт приёмка, - `posting_in_arbitration` — арбитраж, - `posting_created` — создано, - `posting_in_carriage` — в перевозке, - `posting_not_in_carriage` — не добавлено в перевозку, - `posting_registered` — зарегистрировано, - `posting_transferring_to_delivery` (`status=awaiting_deliver`) — передаётся в доставку, - `posting_awaiting_passport_data` — ожидает паспортных данных, - `posting_created` — создано, - `posting_awaiting_registration` — ожидает регистрации, - `posting_registration_error` — ошибка регистрации, - `posting_transferrin… |
| result.postings[].tpl_integration_type | string |  | Тип интеграции со службой доставки: - `ozon` — доставка службой Ozon. - `3pl_tracking` — доставка интегрированной службой. - `non_integrated` — доставка сторонней службой. - `aggregator` — доставка через партнёрскую доставку Ozon. - `hybryd` — схема доставки Почты России. |
| result.postings[].tracking_number | string |  | Трек-номер отправления. |
| result.postings[].tariffication | object (v3FbsTariffication) |  |  |
| result.postings[].tariffication_steps | array<posting.v4.PostingFbsListResponse.Postings.TarifficationStep> |  | Этапы тарификации. |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
