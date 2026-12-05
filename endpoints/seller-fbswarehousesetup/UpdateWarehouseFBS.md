---
spec: seller
path: /v1/warehouse/fbs/update
method: POST
operation_id: UpdateWarehouseFBS
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/update

**operationId:** `UpdateWarehouseFBS`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Обновить склад**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1UpdateWarehouseFBSRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| address_coordinates.latitude | number (double) | да | Широта. |
| address_coordinates.longitude | number (double) | да | Долгота. |
| name | string |  | Название склада. |
| options.comment | string |  | Комментарий для курьера при отгрузке с типом `PICK_UP`. |
| options.courier_phones | array<string> |  | Номера телефонов для курьера при отгрузке с типом `PICK_UP`. |
| options.is_auto_assembly | boolean |  | Признак включённой автосборки. |
| options.is_waybill_enabled | boolean |  | Признак включённой печати транспортной накладной. |
| phone | string |  | Номер телефона склада. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |
| working_days | array<v1UpdateWarehouseFBSRequestWorkingDaysEnum> |  | Рабочие дни склада: - `MONDAY` — понедельник; - `TUESDAY` — вторник; - `WEDNESDAY` — среда; - `THURSDAY` — четверг; - `FRIDAY` — пятница; - `SATURDAY` — суббота; - `SUNDAY` — воскресенье. |
| working_days | array<v1UpdateWarehouseFBSRequestWorkingDaysEnum> |  | Рабочие дни склада: - `MONDAY` — понедельник; - `TUESDAY` — вторник; - `WEDNESDAY` — среда; - `THURSDAY` — четверг; - `FRIDAY` — пятница; - `SATURDAY` — суббота; - `SUNDAY` — воскресенье. |

## Ответы

### 200 — Склад обновлён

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
