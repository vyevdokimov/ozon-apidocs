---
spec: seller
path: /v1/supply-order/status/counter
method: POST
operation_id: SupplyOrderAPI_SupplyOrderStatusCounter
tags: [FBO]
deprecated: false
---

# POST /v1/supply-order/status/counter

**operationId:** `SupplyOrderAPI_SupplyOrderStatusCounter`  
**Теги:** FBO  
**Статус:** актуален

**Количество заявок по статусам**

Возвращает количество заявок в конкретном статусе.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Статус заявки и количество заявок в этом статусе

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items[].count | integer (int32) |  | Количество заявок в статусе. |
| items[].order_state | object (v1OrderState) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
