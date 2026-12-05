---
spec: seller
path: /v1/warehouse/fbs/create/pick-up/timeslot/list
method: POST
operation_id: WarehouseFbsCreatePickUpTimeslotList
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/create/pick-up/timeslot/list

**operationId:** `WarehouseFbsCreatePickUpTimeslotList`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Получить список таймслотов для создания склада с отгрузкой pick-up**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseFbsCreatePickUpTimeslotListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| address_coordinates.latitude | number (double) | да | Широта. |
| address_coordinates.longitude | number (double) | да | Долгота. |
| is_kgt | boolean | да | Признак крупногабаритного товара. |

## Ответы

### 200 — Список таймслотов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| is_pickup_supported | boolean |  | Признак поддержки отгрузки pick-up. |
| timeslots | array<v1WarehouseFbsCreatePickUpTimeslotListResponseTimeslot> |  | Список таймслотов. |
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
