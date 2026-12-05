---
spec: seller
path: /v1/receipts/seller/list
method: POST
operation_id: ReceiptsSellerList
tags: [Receipt]
deprecated: false
---

# POST /v1/receipts/seller/list

**operationId:** `ReceiptsSellerList`  
**Теги:** Receipt  
**Статус:** актуален

**Получить список чеков продавца**

Метод доступен продавцам, которые заключили договор с ТОО «ОЗОН Маркетплейс Казахстан».

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ReceiptsSellerListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| page | integer (int64) |  | Количество страниц, которое нужно пропустить. |
| page_size | integer (int64) |  | Количество элементов на странице. |
| posting_numbers | array<string> |  | Фильтр по номерам отправлений. |

## Ответы

### 200 — Список чеков продавца

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | Признак, что в ответе вернулись не все записи: - `true` — сделайте повторный запрос с новым параметром `page`, чтобы получить остальные значения; - `false` — ответ содержит все записи с чеками. |
| receipts | array<ReceiptsSellerListResponseReceipt> |  | Информация о чеках. |
| receipts[].created_at | string (date-time) |  | Дата создания чека. |
| receipts[].operation_type | object (ReceiptsSellerListResponseReceiptOperationTypeEnum) |  |  |
| receipts[].order_id | integer (int64) |  | Идентификатор заказа. |
| receipts[].parent_receipt_id | string |  | Идентификатор родительского чека. |
| receipts[].posting_numbers | array<string> |  | Номера отправлений. |
| receipts[].receipt_id | string |  | Идентификатор чека. |
| receipts[].receipt_number | string |  | Номер чека. |
| receipts[].type | object (ReceiptsSellerListResponseReceiptTypeEnum) |  |  |
| receipts[].updated_at | string (date-time) |  | Дата обновления. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
