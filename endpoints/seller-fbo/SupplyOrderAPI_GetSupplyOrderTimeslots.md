---
spec: seller
path: /v1/supply-order/timeslot/get
method: POST
operation_id: SupplyOrderAPI_GetSupplyOrderTimeslots
tags: [FBO]
deprecated: false
---

# POST /v1/supply-order/timeslot/get

**operationId:** `SupplyOrderAPI_GetSupplyOrderTimeslots`  
**Теги:** FBO  
**Статус:** актуален

**Интервалы поставки**

Метод устаревает и будет отключён 19 августа 2026 года. Переключитесь на /v2/supply-order/timeslot/list .

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetSupplyOrderTimeslotsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_order_id | integer (int64) | да | Идентификатор заявки на поставку. |

## Ответы

### 200 — Список интервалов поставки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| timeslots | array<v1SupplyOrderTimeslot> |  | Интервалы поставки. |
| timeslots[].from | string (date-time) | да | Начало интервала по местному времени. |
| timeslots[].to | string (date-time) | да | Конец интервала по местному времени. |
| timezone | array<v1Timezone> |  | Часовой пояс. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
