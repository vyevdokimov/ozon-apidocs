---
spec: seller
path: /v1/posting/fbs/split
method: POST
operation_id: FbsSplit
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/posting/fbs/split

**operationId:** `FbsSplit`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Разделить заказ на отправления без сборки**

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Заказ разделён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| parent_posting.posting_number | string |  | Номер изначального отправления. |
| parent_posting.products | array<v1ProductFbsSplit> |  | Список товаров в отправлении. |
| parent_posting.products[].product_id | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |
| parent_posting.products[].quantity | integer (int64) | да | Количество экземпляров. |
| postings | array<v1PostingFbsSplitResponsePosting> |  | Список отправлений, на которые разделился заказ. |
| postings[].posting_number | string |  | Номер отправления. |
| postings[].products | array<v1ProductFbsSplit> |  | Список товаров в отправлении. |
| postings[].products | array<v1ProductFbsSplit> |  | Список товаров в отправлении. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
