---
spec: seller
path: /v1/order/cancel/status
method: POST
operation_id: OrderAPI_OrderCancelStatus
tags: [OrderAPI]
deprecated: false
---

# POST /v1/order/cancel/status

**operationId:** `OrderAPI_OrderCancelStatus`  
**Теги:** OrderAPI  
**Статус:** актуален

**Получить статус отмены заказа**

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1OrderCancelStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_number | string | да | Номер заказа. |

## Ответы

### 200 — Статус отмены заказа

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_number | string |  | Номер заказа. |
| posting_number | array<string> |  | Список отправлений в заказе. |
| state | string |  | Статус отмены заказа: - `Подтверждена`, - `На подтверждении`, - `Отклонена`, - `Ожидает обработки`. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
