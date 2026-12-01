---
spec: seller
path: /v1/warehouse/fbs/create/drop-off/list
method: POST
operation_id: WarehouseAPI_ListDropOffPointsForCreateFBSWarehouse
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/create/drop-off/list

**operationId:** `WarehouseAPI_ListDropOffPointsForCreateFBSWarehouse`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Получить список drop-off пунктов для создания склада**

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1ListDropOffPointsForCreateFBSWarehouseRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| coordinates.latitude | number (double) | да | Широта. |
| coordinates.longitude | number (double) | да | Долгота. |
| country_code | string | да | Код страны в формате ISO 2. |
| is_kgt | boolean | да | `true`, если товар крупногабаритный. |
| search.address | string |  | Адрес drop-off пункта. |
| search.types | array<ListDropOffPointsForCreateFBSWarehouseRequestSearchDropOffPointTypeEnum> |  | Тип drop-off пункта: - `PVZ` — пункт выдачи заказов; - `PPZ` — пункт приёма заказов; - `SC` — сортировочный центр. |
| search.types | array<ListDropOffPointsForCreateFBSWarehouseRequestSearchDropOffPointTypeEnum> |  | Тип drop-off пункта: - `PVZ` — пункт выдачи заказов; - `PPZ` — пункт приёма заказов; - `SC` — сортировочный центр. |

## Ответы

### 200 — Список получен

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| points | array<ListDropOffPointsForCreateFBSWarehouseResponseDropOffPoint> |  | Список пунктов. |
| points[].address | string |  | Адрес drop-off пункта. |
| points[].coordinates.latitude | number (double) |  | Широта. |
| points[].coordinates.longitude | number (double) |  | Долгота. |
| points[].discount_percent | number (float) |  | Процент скидки за передачу отправления. |
| points[].id | string |  | Идентификатор drop-off пункта. |
| points[].last_transit_time_local.hours | integer (int32) |  | Час. |
| points[].last_transit_time_local.minutes | integer (int32) |  | Минута. |
| points[].last_transit_time_local.nanos | integer (int32) |  | Наносекунда. |
| points[].last_transit_time_local.seconds | integer (int32) |  | Секунда. |
| points[].type | object (v1ListDropOffPointsForCreateFBSWarehouseResponseDropOffPointTypeEnum) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
