---
spec: seller
path: /v2/posting/fbo/list
method: POST
operation_id: PostingAPI_GetFboPostingList
tags: [FBO]
deprecated: true
---

# POST /v2/posting/fbo/list

**operationId:** `PostingAPI_GetFboPostingList`  
**Теги:** FBO  
**Статус:** устарел (deprecated)

**Список отправлений**

С 31 августа 2026 года метод будет отключён. Переключитесь на /v3/posting/fbo/list . Возвращает список отправлений за указанный период времени. Если период больше года, вернётся ошибка `PERIOD_IS_TOO_LONG`. Дополнительно можно отфильтровать отправления по их статусу.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `postingGetFboPostingListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| dir | string |  | Направление сортировки: - `ASC` — по возрастанию, - `DESC` — по убыванию. |
| filter.since | string (date-time) | да | Начало периода. |
| filter.status | string |  | Статус отправления. - `awaiting_packaging` — ожидает упаковки, - `awaiting_deliver` — ожидает отгрузки, - `delivering` — доставляется, - `delivered` — доставлено, - `cancelled` — отменено. |
| filter.to | string (date-time) | да | Конец периода. |
| limit | integer (int64) | да | Количество значений в ответе: - максимум — 1000, - минимум — 1. |
| offset | integer (int64) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. Максимальное значение — 20000. |
| translit | boolean |  | Если включена транслитерация адреса из кириллицы в латиницу — `true`. |
| with.analytics_data | boolean |  | Передайте `true`, чтобы добавить в ответ данные аналитики. |
| with.financial_data | boolean |  | Передайте `true`, чтобы добавить в ответ финансовые данные. |
| with.legal_info | boolean |  | Передайте `true`, чтобы добавить в ответ юридическую информацию. |

## Ответы

### 200 — Список отправлений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<v2FboPostingV2> |  | Массив отправлений. |
| result[].additional_data | array<v2AdditionalDataItem> |  |  |
| result[].analytics_data.city | string |  | Город доставки. Только для продавцов из СНГ. |
| result[].analytics_data.delivery_type | string |  | Способ доставки. |
| result[].analytics_data.is_legal | boolean |  | Получатель юридическое лицо: - `true` — юридическое лицо, - `false` — физическое лицо. |
| result[].analytics_data.is_premium | boolean |  | Наличие подписки Premium. |
| result[].analytics_data.payment_type_group_name | string |  | Способ оплаты: - `картой онлайн`, - `карта Ozon Банка`, - `автосписание с карты Ozon Банка при выдаче`, - `сохранённой картой при получении`, - `Система Быстрых Платежей`, - `Ozon Рассрочка`, - `оплата на расчётный счёт`, - `SberPay`, - `предоплата на стороне внешнего продавца`. |
| result[].analytics_data.warehouse_id | integer (int64) |  | Идентификатор склада. |
| result[].analytics_data.warehouse_name | string |  | Название склада отправки заказа. |
| result[].analytics_data.client_delivery_date_begin | string (date-time) |  | Дата и время начала доставки. Только для отправлений, оформленных через [Ozon Доставку](#tag/OzonLogistics). |
| result[].analytics_data.client_delivery_date_end | string (date-time) |  | Ожидаемая дата, до которой заказ будет доставлен. Только для отправлений, оформленных через [Ozon Доставку](#tag/OzonLogistics). |
| result[].cancel_reason_id | integer (int64) |  | Идентификатор причины отмены отправления. |
| result[].created_at | string (date-time) |  | Дата и время создания отправления. |
| result[].financial_data.cluster_from | string |  | Код региона, откуда отправляется заказ. |
| result[].financial_data.cluster_to | string |  | Код региона, куда доставляется заказ. |
| result[].financial_data.products | array<PostingFinancialDataProductV2> |  | Список товаров в заказе. |
| result[].in_process_at | string (date-time) |  | Дата и время начала обработки отправления. |
| result[].legal_info.company_name | string |  | Название компании. |
| result[].legal_info.inn | string |  | ИНН. |
| result[].legal_info.kpp | string |  | КПП. |
| result[].order_id | integer (int64) |  | Идентификатор заказа, к которому относится отправление. |
| result[].order_number | string |  | Номер заказа, к которому относится отправление. |
| result[].posting_number | string |  | Номер отправления. |
| result[].products | array<v2PostingProduct> |  | Список товаров в отправлении. |
| result[].products | array<v2PostingProduct> |  | Список товаров в отправлении. |
| result[].status | string |  | Статус отправления: - `awaiting_packaging` — ожидает упаковки, - `awaiting_deliver` — ожидает отгрузки, - `delivering` — доставляется, - `delivered` — доставлено, - `cancelled` — отменено. |
| result[].substatus | string |  | Подстатус отправления: - `posting_split_pending`, `posting_created` — создано; - `posting_packing` — на упаковке; - `posting_transferring_to_delivery` — передаётся в доставку; - `posting_on_way_to_city` — на пути в город доставки; - `posting_returned_to_warehouse` — возвращено на склад; - `posting_transferred_to_courier_service` — передаётся в службу доставки; - `posting_in_courier_service` — курьер в пути; - `posting_on_way_to_pickup_point` — в пути в пункт выдачи; - `posting_in_pickup_point` — в пункте выдачи; - `posting_delivered` — доставлено курьером; - `posting_received` — получено в пу… |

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
