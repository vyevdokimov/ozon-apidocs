---
spec: seller
path: /v1/warehouse/erfbs/update
method: POST
operation_id: WarehouseERFBSUpdate
tags: [rFBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/erfbs/update

**operationId:** `WarehouseERFBSUpdate`  
**Теги:** rFBSWarehouseSetup  
**Статус:** актуален

**Обновить склад**

[Подробнее о схеме realFBS Express](https://seller-edu.ozon.ru/rfbs/scheme-of-work/rfbs-express#%D1%87%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-realfbs-express)

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseERFBSUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| is_auto_assembly | boolean |  | `true`, если на складе доступна автосборка. |
| min_order_value | integer (int64) |  | Минимальная стоимость заказа. |
| name | string |  | Название склада. |
| phone | string |  | Номер телефона склада. |
| timetable_warehouse.holidays | array<v1WarehouseERFBSUpdateRequestHolidays> |  | Выходные дни склада. |
| timetable_warehouse.holidays[].day | string |  | День в формате `YYYY-MM-DD`. |
| timetable_warehouse.holidays[].from | string |  | Время начала выходного дня в формате `HH:MM`. |
| timetable_warehouse.holidays[].to | string |  | Время окончания выходного дня в формате `HH:MM`. |
| timetable_warehouse.working_days | array<v1WarehouseERFBSUpdateRequestWorkingDays> |  | Рабочие дни склада. |
| timetable_warehouse.working_days[].day | object (v1WarehouseERFBSUpdateRequestWorkingDaysDayEnum) |  |  |
| timetable_warehouse.working_days[].from | string |  | Время начала рабочего дня в формате `HH:MM`. |
| timetable_warehouse.working_days[].to | string |  | Время окончания рабочего дня в формате `HH:MM`. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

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
