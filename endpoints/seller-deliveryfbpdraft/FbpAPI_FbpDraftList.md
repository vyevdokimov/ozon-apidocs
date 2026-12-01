---
spec: seller
path: /v1/fbp/draft/list
method: POST
operation_id: FbpAPI_FbpDraftList
tags: [DeliveryFBPDraft]
deprecated: false
---

# POST /v1/fbp/draft/list

**operationId:** `FbpAPI_FbpDraftList`  
**Теги:** DeliveryFBPDraft  
**Статус:** актуален

**Список черновиков поставки**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpDraftListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| count | integer (int32) | да | Количество элементов в ответе. |
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. Оставьте это поле пустым при выполнении первого запроса. Чтобы получить следующие значения, укажите `last_id` из ответа предыдущего запроса. |

## Ответы

### 200 — Список черновиков поставки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | `true`, если в ответе вернулись не все значения. |
| items | array<v1FbpDraftListResponseItem> |  | Черновики. |
| items[].bundle_id | string |  | Идентификатор списка провалидированных товаров. |
| items[].cancellation_state.cancellation_error | object (CancellationStateCancellationError) |  |  |
| items[].cancellation_state.cancellation_status | object (v1CancellationStateStatus) |  |  |
| items[].created_at | string (date-time) |  | Дата создания черновика. |
| items[].deleted_at | string (date-time) |  | Дата удаления черновика. |
| items[].delivery_details.direct_details | object (v1DeliveryDetailsDirectDetails) |  |  |
| items[].delivery_details.drop_off_point | object (DeliveryDetailsDropOffPointDetails) |  |  |
| items[].delivery_details.pickup_details | object (v1DeliveryDetailsPickUpDetails) |  |  |
| items[].delivery_details.supply_type | object (DeliveryDetailsSupplyType) |  |  |
| items[].editable | boolean |  | `true`, если черновик можно изменить. |
| items[].id | integer (int64) |  | Идентификатор черновика. |
| items[].is_cancelable | boolean |  | `true`, если черновик можно отменить. |
| items[].is_deletable | boolean |  | `true`, если черновик можно удалить. |
| items[].locked | boolean |  | `true`, если черновик заблокирован. |
| items[].package_units_count | integer (int32) |  | Количество грузомест. |
| items[].status | object (v1DraftStatusEnum) |  |  |
| items[].supply_id | string |  | Идентификатор поставки. |
| items[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
