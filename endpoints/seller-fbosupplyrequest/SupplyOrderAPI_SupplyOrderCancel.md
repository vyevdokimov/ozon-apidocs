---
spec: seller
path: /v1/supply-order/cancel
method: POST
operation_id: SupplyOrderAPI_SupplyOrderCancel
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/supply-order/cancel

**operationId:** `SupplyOrderAPI_SupplyOrderCancel`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Отменить заявку на поставку**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SupplyOrderCancelRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_id | integer (int64) | да | Идентификатор заявки на поставку. |

## Ответы

### 200 — Отмена заявки на поставку в процессе

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string |  | Идентификатор операции на отмену заявки. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
