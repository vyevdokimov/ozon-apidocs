---
spec: seller
path: /v1/warehouse/fbs/create
method: POST
operation_id: WarehouseAPI_CreateWarehouseFBS
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/create

**operationId:** `WarehouseAPI_CreateWarehouseFBS`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Создать склад**

Если создаёте склад с доставкой в drop-off пункт, используйте метод [/v1/warehouse/fbs/create/drop-off/list](#operation/WarehouseAPI_ListDropOffPointsForCreateFBSWarehouse), чтобы получить точки.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1CreateWarehouseFBSRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| address_coordinates.latitude | number (double) | да | Широта. |
| address_coordinates.longitude | number (double) | да | Долгота. |
| courier_return_warehouse_info.comment | string |  | Комментарий для курьера. |
| courier_return_warehouse_info.courier_return_warehouse_id | integer (int64) |  | Идентификатор пункта возврата из метода [/v1/warehouse/fbs/create/return-point/list](#operation/WarehouseFBSCreateReturnPointList). |
| courier_return_warehouse_info.is_courier_return_warehouse_match | boolean |  | `true`, чтобы созданный склад стал возвратным. |
| cut_in_time | integer (int64) | да | Время на приём заказов в минутах. Например, если вы передадите `3000`, приём заказов будет завершён через 50 часов с момента передачи. |
| drop_off_point_id | integer (int64) |  | Идентификатор drop-off пункта. |
| first_mile_type | object (CreateWarehouseFBSRequestFirstMileTypeEnum) | да |  |
| is_kgt | boolean | да | `true`, если товар крупногабаритный. |
| name | string | да | Название склада. |
| options.comment | string |  | Комментарий для курьера при отгрузке с типом `PICK_UP`. |
| options.courier_phones | array<string> |  | Номера телефонов для курьера при отгрузке с типом `PICK_UP`. Укажите в формате +7(XXX)XXX-XX-XX. |
| options.is_auto_assembly | boolean |  | `true`, если автосборка включена. |
| options.is_waybill_enabled | boolean |  | `true`, если печать транспортной накладной включена. |
| phone | string | да | Номер телефона склада. Укажите в формате +7(XXX)XXX-XX-XX. |
| timeslot_id | integer (int64) | да | Идентификатор таймслота. |
| return_point_id | integer (int64) |  | Идентификатор пункта возврата. Получите значение параметра методом [/v1/warehouse/fbs/create/return-point/list](#operation/WarehouseFBSCreateReturnPointList). |
| working_days | array<CreateWarehouseFBSRequestWorkingDaysEnum> |  | Рабочие дни склада: - `MONDAY` — понедельник, - `TUESDAY` — вторник, - `WEDNESDAY` — среда, - `THURSDAY` — четверг, - `FRIDAY` — пятница, - `SATURDAY` — суббота, - `SUNDAY` — воскресенье. |
| working_days | array<CreateWarehouseFBSRequestWorkingDaysEnum> |  | Рабочие дни склада: - `MONDAY` — понедельник, - `TUESDAY` — вторник, - `WEDNESDAY` — среда, - `THURSDAY` — четверг, - `FRIDAY` — пятница, - `SATURDAY` — суббота, - `SUNDAY` — воскресенье. |

## Ответы

### 200 — Склад создан

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string |  | Идентификатор операции на создание FBS-склада. Чтобы получить статус операции, используйте метод [/v1/warehouse/operation/status](#operation/GetWarehouseFBSOperationStatus). |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
