---
spec: seller
path: /v1/warehouse/fbs/pickup/planning/list
method: POST
operation_id: WarehouseFbsPickUpPlanningList
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/pickup/planning/list

**operationId:** `WarehouseFbsPickUpPlanningList`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Получить список складов для планирования отгрузок курьеру**

Чтобы создать отгрузку, используйте метод [/v1/warehouse/fbs/pickup/courier/create](#operation/WarehouseFbsPickUpCourierCreate). [Подробнее об отгрузках курьеру на FBS в Базе знаний](https://seller-edu.ozon.ru/fbs/ozon-logistika/otgruzka-kyruery)

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Список складов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.warehouses | array<WarehouseFbsPickUpPlanningListResponseResultWarehouse> |  | Информация о складах. |
| result.warehouses[].can_modify_pickup_plan | boolean |  | `true`, если можно изменить возможность планирования вызова курьера. |
| result.warehouses[].has_postings_to_be_planned | boolean |  | `true`, если есть отправления для отгрузки. |
| result.warehouses[].is_pickup_planned | boolean |  | `true`, если запланирована отгрузка курьером. |
| result.warehouses[].last_pickup_plan_date_at | string (date-time) |  | Дата и время окончания планирования выезда курьера. |
| result.warehouses[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| result.warehouses[].warehouse_name | string |  | Название склада. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
