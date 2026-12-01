---
spec: seller
path: /v1/warehouse/fbs/update/drop-off/list
method: POST
operation_id: WarehouseAPI_ListDropOffPointsForUpdateFBSWarehouse
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/update/drop-off/list

**operationId:** `WarehouseAPI_ListDropOffPointsForUpdateFBSWarehouse`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Получить список drop-off пунктов для изменения информации склада**

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1ListDropOffPointsForUpdateFBSWarehouseRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| search.address | string |  | Поиск по адресу drop-off пункта. |
| search.types | array<ListDropOffPointsForUpdateFBSWarehouseRequestSearchDropOffPointTypeEnum> |  | Тип drop-off пункта: - `PVZ` — пункт выдачи заказов; - `PPZ` — пункт приёма заказов; - `SC` — сортировочный центр. |
| search.types | array<ListDropOffPointsForUpdateFBSWarehouseRequestSearchDropOffPointTypeEnum> |  | Тип drop-off пункта: - `PVZ` — пункт выдачи заказов; - `PPZ` — пункт приёма заказов; - `SC` — сортировочный центр. |
| warehouse_id | integer (int64) | да | Фильтр по существующему FBS-складу. |

## Ответы

### 200 — Список получен

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| points | array<ListDropOffPointsForUpdateFBSWarehouseResponseDropOffPoint> |  | Список пунктов. |
| points[].address | string |  | Адрес drop-off пункта. |
| points[].coordinates.latitude | number (double) |  | Широта. |
| points[].coordinates.longitude | number (double) |  | Долгота. |
| points[].discount_percent | number (float) |  | Процент скидки за передачу отправления. |
| points[].id | string |  | Идентификатор drop-off пункта. |
| points[].last_transit_time_local.hours | integer (int32) |  | Час. |
| points[].last_transit_time_local.minutes | integer (int32) |  | Минута. |
| points[].last_transit_time_local.nanos | integer (int32) |  | Наносекунда. |
| points[].last_transit_time_local.seconds | integer (int32) |  | Секунда. |
| points[].type | object (ListDropOffPointsForUpdateFBSWarehouseResponseDropOffPointDropOffPointTypeEnum) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
