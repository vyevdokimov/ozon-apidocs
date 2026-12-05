---
spec: seller
path: /v1/warehouse/fbs/update/pick-up/timeslot/list
method: POST
operation_id: WarehouseFbsUpdatePickUpTimeslotList
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/update/pick-up/timeslot/list

**operationId:** `WarehouseFbsUpdatePickUpTimeslotList`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Получить список таймслотов для обновления склада с отгрузкой pick-up**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseFbsUpdatePickUpTimeslotListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Список таймслотов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| timeslots | array<v1WarehouseFbsUpdatePickUpTimeslotListResponseTimeslot> |  | Список таймслотов. |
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
