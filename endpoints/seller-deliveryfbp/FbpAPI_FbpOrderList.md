---
spec: seller
path: /v1/fbp/order/list
method: POST
operation_id: FbpAPI_FbpOrderList
tags: [DeliveryFBP]
deprecated: false
---

# POST /v1/fbp/order/list

**operationId:** `FbpAPI_FbpOrderList`  
**Теги:** DeliveryFBP  
**Статус:** актуален

**Получить список поставок**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpOrderListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| count | integer (int32) | да | Количество поставок в ответе. |
| last_id | integer (int64) |  | Идентификатор последней поставки на странице. Для первого запроса оставьте это поле пустым. Чтобы получить следующие значения, укажите `id` последней поставки из ответа предыдущего запроса. |

## Ответы

### 200 — Список поставок

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | `true`, если в ответе вернули не все поставки. |
| items | array<v1FbpOrderListResponseItem> |  | Поставки. |
| items[].attention_reasons | array<v1OrderAttentionTypeEnum> |  | Причины предупреждения: - `ORDER_ATTENTION_TYPE_UNSPECIFIED` — не определена; - `OLD` — устаревшая заявка; - `TIME_SLOT_EXPIRED` — таймслот просрочен. |
| items[].attention_reasons | array<v1OrderAttentionTypeEnum> |  | Причины предупреждения: - `ORDER_ATTENTION_TYPE_UNSPECIFIED` — не определена; - `OLD` — устаревшая заявка; - `TIME_SLOT_EXPIRED` — таймслот просрочен. |
| items[].bundle_summary.rounded_total_volume_in_litres | number (double) |  | Общий объём товаров в литрах. |
| items[].bundle_summary.total_item_count | integer (int32) |  | Количество SKU в поставке. |
| items[].bundle_summary.total_quantity | integer (int32) |  | Количество единиц товаров в поставке. |
| items[].can_be_cancelled | boolean |  | `true`, если заявку можно отменить. |
| items[].cancellation_state.cancellation_error | object (CancellationStateCancellationError) |  |  |
| items[].cancellation_state.cancellation_status | object (v1CancellationStateStatus) |  |  |
| items[].created_date | string (date-time) |  | Дата создания поставки. |
| items[].delivery_details.direct_details | object (v1DeliveryDetailsDirectDetails) |  |  |
| items[].delivery_details.drop_off_point | object (DeliveryDetailsDropOffPointDetails) |  |  |
| items[].delivery_details.pickup_details | object (v1DeliveryDetailsPickUpDetails) |  |  |
| items[].delivery_details.supply_type | object (DeliveryDetailsSupplyType) |  |  |
| items[].has_consignment_note | boolean |  | `true`, если есть подписанные документы. |
| items[].has_label | boolean |  | `true`, если есть этикетки. |
| items[].id | integer (int64) |  | Идентификатор заявки на поставку. |
| items[].locked | boolean |  | `true`, если нельзя редактировать поставку. |
| items[].order_number | string |  | Номер поставки. |
| items[].package_units_count | integer (int32) |  | Количество грузомест. |
| items[].receive_date | string (date-time) |  | Дата и время принятия поставки. |
| items[].status | object (v1OrderStatusEnum) |  |  |
| items[].supply_id | string |  | Идентификатор поставки. |
| items[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| last_id | integer (int64) |  | Идентификатор последней поставки на странице. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
