---
spec: seller
path: /v1/warehouse/fbs/pickup/courier/cancel
method: POST
operation_id: WarehouseFbsPickUpCourierCancel
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/pickup/courier/cancel

**operationId:** `WarehouseFbsPickUpCourierCancel`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Отменить вызов курьера на забор отгрузки pick-up**

Метод позволяет отменить запланированный приезд курьера. [Подробнее об отгрузках курьеру на FBS в Базе знаний](https://seller-edu.ozon.ru/fbs/ozon-logistika/otgruzka-kyruery)

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseFbsPickUpCourierCancelRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Вызов отменён


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
