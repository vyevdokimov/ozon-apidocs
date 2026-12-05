---
spec: seller
path: /v1/supply-order/timeslot/status
method: POST
operation_id: SupplyOrderAPI_GetSupplyOrderTimeslotStatus
tags: [FBO]
deprecated: false
---

# POST /v1/supply-order/timeslot/status

**operationId:** `SupplyOrderAPI_GetSupplyOrderTimeslotStatus`  
**Теги:** FBO  
**Статус:** актуален

**Статус интервала поставки**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetSupplyOrderTimeslotStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string | да | Идентификатор операции. |

## Ответы

### 200 — Статус данных

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors | array<v1UpdateTimeslotError> |  | Возможные ошибки: - `UNSPECIFIED` — статус не указан; - `INVALID_ORDER_STATE` — неверный статус заказа; - `INCOMPATIBLE_ORDER_FLOW` — неверный статус интервала поставки; - `SET_TIMESLOT_DEADLINE_EXCEED` — заявка на поставку просрочена; - `OUT_OF_ALLOWED_RANGE` — вы ввели некорректное значение интервала поставки; - `ORDER_NOT_BELONG_CONTRACTOR` — заявка создана другим юридическом лицом, работать с ней не получится; - `ORDER_NOT_BELONG_COMPANY` — заявка не принадлежит вашему кабинету, работать с ней не получится; - `UPDATE_TIMESLOT_ERROR_PICKUP_ORDER_LIMIT_EXCEEDED` — превышен суточный лимит на… |
| errors | array<v1UpdateTimeslotError> |  | Возможные ошибки: - `UNSPECIFIED` — статус не указан; - `INVALID_ORDER_STATE` — неверный статус заказа; - `INCOMPATIBLE_ORDER_FLOW` — неверный статус интервала поставки; - `SET_TIMESLOT_DEADLINE_EXCEED` — заявка на поставку просрочена; - `OUT_OF_ALLOWED_RANGE` — вы ввели некорректное значение интервала поставки; - `ORDER_NOT_BELONG_CONTRACTOR` — заявка создана другим юридическом лицом, работать с ней не получится; - `ORDER_NOT_BELONG_COMPANY` — заявка не принадлежит вашему кабинету, работать с ней не получится; - `UPDATE_TIMESLOT_ERROR_PICKUP_ORDER_LIMIT_EXCEEDED` — превышен суточный лимит на… |
| status | object (v1GetSupplyOrderTimeslotStatusResponseStatus) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
