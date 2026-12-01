---
spec: seller
path: /v1/order/cancel/check
method: POST
operation_id: OrderAPI_OrderCancelCheck
tags: [OrderAPI]
deprecated: false
---

# POST /v1/order/cancel/check

**operationId:** `OrderAPI_OrderCancelCheck`  
**Теги:** OrderAPI  
**Статус:** актуален

**Проверить возможность отмены заказа**

Возвращает возможность отмены заказа для покупателя.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1OrderCancelCheckRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_number | string | да | Номер заказа. |

## Ответы

### 200 — Результат проверки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cancellable | boolean |  | `true`, если заказ можно отменить. |
| order_number | string |  | Номер заказа. |
| posting_groups | array<OrderCancelCheckResponsePostingGroup> |  | Группы отправлений. |
| posting_groups[].posting_numbers | array<string> |  | Список отправлений в группе. |
| postings | array<OrderCancelCheckResponsePosting> |  | Информация о возможности отмены отправлений. |
| postings[].cancellable | boolean |  | `true`, если отправление можно отменить. |
| postings[].posting_number | string |  | Идентификатор отправления. |
| postings[].why_not_cancellable | string |  | Причина, по которой отправление нельзя отменить. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
