---
spec: seller
path: /v1/warehouse/fbs/update/return-point/list
method: POST
operation_id: WarehouseFBSUpdateReturnPointList
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/update/return-point/list

**operationId:** `WarehouseFBSUpdateReturnPointList`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Получить список пунктов возврата для обновления склада**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseFBSUpdateReturnPointListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| current_dropoff_point_id | integer (int64) |  | Идентификатор выбранной точки отгрузки на складе. |
| current_return_point_id | integer (int64) |  | Установленный пункт возврата. Получите значение параметра методом [/v1/warehouse/fbs/return-mile/info](#operation/WarehouseFBSReturnMileInfo). |
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. |
| limit | integer (int32) | да | Количество значений в ответе. |
| search.address | string |  | Адрес пункта возврата. |
| search.types | array<v1WarehouseFBSUpdateReturnPointListRequestSearchReturnPointTypeEnum> |  | Тип пункта возврата: - `PVZ` — пункт выдачи заказов; - `PPZ` — пункт приёма заказов; - `SC` — сортировочный центр. |
| search.types | array<v1WarehouseFBSUpdateReturnPointListRequestSearchReturnPointTypeEnum> |  | Тип пункта возврата: - `PVZ` — пункт выдачи заказов; - `PPZ` — пункт приёма заказов; - `SC` — сортировочный центр. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | Признак, что в ответе вернули не все пункты возврата. |
| is_selected_point_available | boolean |  | Признак доступности пункта возврата для выбора. |
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. |
| points | array<v1WarehouseFBSUpdateReturnPointListResponseReturnPoint> |  | Список пунктов возврата. |
| points[].address | string |  | Адрес пункта возврата. |
| points[].coordinates.latitude | number (double) |  | Широта. |
| points[].coordinates.longitude | number (double) |  | Долгота. |
| points[].id | integer (int64) |  | Идентификатор пункта возврата. |
| points[].name | string |  | Название пункта возврата. |
| points[].type | object (v1WarehouseFBSUpdateReturnPointListResponseReturnPointTypeEnum) |  |  |
| points[].utc_offset | integer (int32) |  | Смещение часового пояса от UTC-0 в минутах. |
| points[].working_days | array<v1WarehouseFBSUpdateReturnPointListResponseWorkingDays> |  | Рабочие дни пункта. |
| points[].working_days | array<v1WarehouseFBSUpdateReturnPointListResponseWorkingDays> |  | Рабочие дни пункта. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
