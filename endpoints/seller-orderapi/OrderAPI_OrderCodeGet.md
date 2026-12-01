---
spec: seller
path: /v1/order/code/get
method: POST
operation_id: OrderAPI_OrderCodeGet
tags: [OrderAPI]
deprecated: false
---

# POST /v1/order/code/get

**operationId:** `OrderAPI_OrderCodeGet`  
**Теги:** OrderAPI  
**Статус:** актуален

**Получить код выдачи заказа**

Метод возвращает код выдачи заказа для покупателя. Используйте полученный код, чтобы сформировать QR-код.

## Параметры

Параметров нет.

## Тело запроса

Схема: `order.v1.OrderCodeGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_number | string | да | Номер заказа. |

## Ответы

### 200 — Код выдачи заказа

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | string |  | Код выдачи. |
| valid_until | string (date-time) |  | Дата и время, до которого действует код выдачи. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
