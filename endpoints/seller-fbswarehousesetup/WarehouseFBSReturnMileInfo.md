---
spec: seller
path: /v1/warehouse/fbs/return-mile/info
method: POST
operation_id: WarehouseFBSReturnMileInfo
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/return-mile/info

**operationId:** `WarehouseFBSReturnMileInfo`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Получить информацию о возвратной миле**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseFBSReturnMileInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| warehouse_ids | array<string> | да | Идентификаторы складов. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| return_mile_settings | array<WarehouseFBSReturnMileInfoResponseWarehouseReturnMileSettings> |  | Информация о возвратной миле на складе. |
| return_mile_settings[].is_return_mile_required | boolean |  | Признак, что необходимо установить пункт возврата. |
| return_mile_settings[].return_point.address | string |  | Адрес пункта возврата. |
| return_mile_settings[].return_point.coordinates | object (v1WarehouseFBSReturnMileInfoResponseCoordinates) |  |  |
| return_mile_settings[].return_point.id | integer (int64) |  | Идентификатор пункта возврата. |
| return_mile_settings[].return_point.name | string |  | Название пункта возврата. |
| return_mile_settings[].return_point.type | object (v1WarehouseFBSReturnMileInfoResponseReturnPointTypeEnum) |  |  |
| return_mile_settings[].return_point.utc_offset | integer (int32) |  | Смещение часового пояса от UTC-0 в минутах. |
| return_mile_settings[].return_point.working_days | array<v1WarehouseFBSReturnMileInfoResponseWorkingDays> |  | Рабочие дни пункта возврата. |
| return_mile_settings[].warehouse_id | integer (int64) |  | Идентификатор склада. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
