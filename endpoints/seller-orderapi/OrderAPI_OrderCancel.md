---
spec: seller
path: /v1/order/cancel
method: POST
operation_id: OrderAPI_OrderCancel
tags: [OrderAPI]
deprecated: false
---

# POST /v1/order/cancel

**operationId:** `OrderAPI_OrderCancel`  
**Теги:** OrderAPI  
**Статус:** актуален

**Отменить заказ**

Отменяет заказ со всеми отправлениями. Используйте идентификатор причины отмены `reasons.id` из метода [/v1/cancel-reason/list-by-order](#operation/CancelReasonListByOrder).

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1OrderCancelRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_number | string | да | Номер заказа. |
| reason_id | integer (int32) | да | Идентификатор причины отмены заказа. |
| reason_message | string |  | Причина отмены заказа. |

## Ответы

### 200 — Заказ отменён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| message | string |  | Статус обработки отмены. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
