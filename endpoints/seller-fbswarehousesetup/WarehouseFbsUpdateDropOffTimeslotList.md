---
spec: seller
path: /v1/warehouse/fbs/update/drop-off/timeslot/list
method: POST
operation_id: WarehouseFbsUpdateDropOffTimeslotList
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/update/drop-off/timeslot/list

**operationId:** `WarehouseFbsUpdateDropOffTimeslotList`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Получить список таймслотов для обновления склада с отгрузкой drop-off**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseFbsUpdateDropOffTimeslotListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| drop_off_point_id | integer (int64) | да | Идентификатор drop-off пункта. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Список таймслотов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| timeslots | array<v1WarehouseFbsUpdateDropOffTimeslotListResponseTimeslot> |  | Список таймслотов. |
| timeslots[].acceptance_end_time_local | string |  | Местное время окончания приёма заказа. |
| timeslots[].acceptance_start_time_local | string |  | Местное время начала приёма заказа. |
| timeslots[].from | string |  | Время начала таймслота. |
| timeslots[].id | integer (int64) |  | Идентификатор таймслота. |
| timeslots[].to | string |  | Время окончания таймслота. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
