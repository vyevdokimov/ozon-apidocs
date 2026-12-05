---
spec: seller
path: /v1/supply-order/cancel/status
method: POST
operation_id: SupplyOrderAPI_SupplyOrderCancelStatus
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/supply-order/cancel/status

**operationId:** `SupplyOrderAPI_SupplyOrderCancelStatus`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Получить статус отмены заявки на поставку**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SupplyOrderCancelStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string | да | Идентификатор операции на отмену заявки на поставку. |

## Ответы

### 200 — Статус отмены заявки на поставку

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<SupplyOrderCancelStatusResponseCancelOrderError> |  | Причина, по которой не удалось отменить заявку на поставку: - `INVALID_ORDER_STATE` — неверный статус заявки на поставку. - `ORDER_IS_VIRTUAL` — заявка виртуальная. - `ORDER_DOES_NOT_BELONG_TO_CONTRACTOR` — заявка на поставку не принадлежит вашему юридическому лицу. - `ORDER_DOES_NOT_BELONG_TO_COMPANY` — заявка на поставку не принадлежит продавцу. - `OTHER_ASYNCHRONOUS_OPERATION_IN_PROGRESS` — заявка на поставку в процессе отмены. |
| error_reasons | array<SupplyOrderCancelStatusResponseCancelOrderError> |  | Причина, по которой не удалось отменить заявку на поставку: - `INVALID_ORDER_STATE` — неверный статус заявки на поставку. - `ORDER_IS_VIRTUAL` — заявка виртуальная. - `ORDER_DOES_NOT_BELONG_TO_CONTRACTOR` — заявка на поставку не принадлежит вашему юридическому лицу. - `ORDER_DOES_NOT_BELONG_TO_COMPANY` — заявка на поставку не принадлежит продавцу. - `OTHER_ASYNCHRONOUS_OPERATION_IN_PROGRESS` — заявка на поставку в процессе отмены. |
| result.is_order_cancelled | boolean |  | `true`, если заявка на поставку отменена. |
| result.supplies | array<SupplyOrderCancelStatusResponseCancelSupplyResults> |  | Список отменённых поставок. |
| result.supplies[].error_reasons | array<CancelSupplyResultsCancelSupplyError> |  | Причина, по которой не удалось отменить поставки: - `INVALID_SUPPLY_STATE` — неверный статус поставки. - `SUPPLY_DOES_NOT_BELONG_TO_CONTRACTOR` — поставка не принадлежит юридическому лицу. - `SUPPLY_DOES_NOT_BELONG_TO_COMPANY` — поставка не принадлежит продавцу. - `SUPPLY_DOES_NOT_BELONG_TO_ORDER` — поставка не принадлежит заявке на поставку. - `SUPPLY_BELONGS_TO_VIRTUAL_ORDER` — поставка принадлежит виртуальной заявке на поставку. - `OTHER_ASYNCHRONOUS_OPERATION_IN_PROGRESS` — поставка в процессе отмены. |
| result.supplies[].is_supply_cancelled | boolean |  | `true`, если поставка отменена. |
| result.supplies[].supply_id | integer (int64) |  | Идентификатор поставки. |
| status | object (v1SupplyOrderCancelStatusResponseStatus) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
