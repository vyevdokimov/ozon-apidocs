---
spec: seller
path: /v1/warehouse/fbs/first-mile/update
method: POST
operation_id: UpdateWarehouseFBSFirstMile
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/first-mile/update

**operationId:** `UpdateWarehouseFBSFirstMile`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Обновить первую милю**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1UpdateWarehouseFBSFirstMileRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| courier_return_warehouse_info.comment | string |  | Комментарий для курьера. |
| courier_return_warehouse_info.courier_return_warehouse_id | integer (int64) |  | Идентификатор пункта возврата из метода [/v1/warehouse/fbs/create/return-point/list](#operation/WarehouseFBSCreateReturnPointList). |
| courier_return_warehouse_info.is_courier_return_warehouse_match | boolean |  | `true`, чтобы выбрать склад как возвратный. |
| cut_in_time | integer (int64) | да | Время на приём заказов в минутах. Например, если вы передадите `3000`, приём заказов будет завершён через 50 часов с момента передачи. |
| drop_off_point_id | integer (int64) |  | Идентификатор drop-off пункта. Если `first_mile_type = DROP_OFF`, параметр обязательный. |
| first_mile_type | object (v1UpdateWarehouseFBSFirstMileRequestFirstMileTypeEnum) | да |  |
| timeslot_id | integer (int64) | да | Идентификатор таймслота. |
| return_point_id | integer (int64) |  | Идентификатор пункта возврата. Получите значение параметра методом [/v1/warehouse/fbs/update/return-point/list](#operation/WarehouseFBSUpdateReturnPointList). |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Первая миля обновлена

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string |  | Идентификатор операции. Получите статус операции методом [/v1/warehouse/operation/status](#operation/GetWarehouseFBSOperationStatus). |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
