---
spec: seller
path: /v1/warehouse/fbs/pickup/courier/create
method: POST
operation_id: WarehouseFbsPickUpCourierCreate
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/pickup/courier/create

**operationId:** `WarehouseFbsPickUpCourierCreate`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Создать вызов курьера на забор отгрузки pick-up**

Метод позволяет запланировать приезд курьера для отгрузки ему отправлений. [Подробнее об отгрузках курьеру на FBS в Базе знаний](https://seller-edu.ozon.ru/fbs/ozon-logistika/otgruzka-kyruery)

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseFbsPickUpCourierCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| warehouse_id | integer (int64) | да | Идентификатор склада. Чтобы получить список складов для планирования выездов, используйте [/v1/warehouse/fbs/pickup/planning/list](#operation/WarehouseFbsPickUpPlanningList). |

## Ответы

### 200 — Вызов создан


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
