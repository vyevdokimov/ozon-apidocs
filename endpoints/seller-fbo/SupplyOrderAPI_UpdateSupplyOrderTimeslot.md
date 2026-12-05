---
spec: seller
path: /v1/supply-order/timeslot/update
method: POST
operation_id: SupplyOrderAPI_UpdateSupplyOrderTimeslot
tags: [FBO]
deprecated: false
---

# POST /v1/supply-order/timeslot/update

**operationId:** `SupplyOrderAPI_UpdateSupplyOrderTimeslot`  
**Теги:** FBO  
**Статус:** актуален

**Обновить интервал поставки**

Вы можете отправить не больше 300 запросов в час.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1UpdateSupplyOrderTimeslotRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_order_id | integer (int64) | да | Идентификатор заявки на поставку. |
| timeslot.from | string (date-time) | да | Начало интервала по местному времени. |
| timeslot.to | string (date-time) | да | Конец интервала по местному времени. |

## Ответы

### 200 — Интервал обновлён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors | array<v1UpdateTimeslotError> |  | Возможные ошибки: - `UNSPECIFIED` — статус не указан; - `INVALID_ORDER_STATE` — неверный статус заказа; - `INCOMPATIBLE_ORDER_FLOW` — неверный статус интервала поставки; - `SET_TIMESLOT_DEADLINE_EXCEED` — заявка на поставку просрочена; - `OUT_OF_ALLOWED_RANGE` — вы ввели некорректное значение интервала поставки; - `ORDER_NOT_BELONG_CONTRACTOR` — заявка создана другим юридическим лицом, работать с ней не получится; - `ORDER_NOT_BELONG_COMPANY` — заявка не принадлежит вашему кабинету, работать с ней не получится; - `UPDATE_TIMESLOT_ERROR_PICKUP_ORDER_LIMIT_EXCEEDED` — превышен суточный лимит на… |
| errors | array<v1UpdateTimeslotError> |  | Возможные ошибки: - `UNSPECIFIED` — статус не указан; - `INVALID_ORDER_STATE` — неверный статус заказа; - `INCOMPATIBLE_ORDER_FLOW` — неверный статус интервала поставки; - `SET_TIMESLOT_DEADLINE_EXCEED` — заявка на поставку просрочена; - `OUT_OF_ALLOWED_RANGE` — вы ввели некорректное значение интервала поставки; - `ORDER_NOT_BELONG_CONTRACTOR` — заявка создана другим юридическим лицом, работать с ней не получится; - `ORDER_NOT_BELONG_COMPANY` — заявка не принадлежит вашему кабинету, работать с ней не получится; - `UPDATE_TIMESLOT_ERROR_PICKUP_ORDER_LIMIT_EXCEEDED` — превышен суточный лимит на… |
| operation_id | string |  | Идентификатор операции. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
