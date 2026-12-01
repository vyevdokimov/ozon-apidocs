---
spec: seller
path: /v1/return/pass/create
method: POST
operation_id: returnPassCreate
tags: [Pass]
deprecated: false
---

# POST /v1/return/pass/create

**operationId:** `returnPassCreate`  
**Теги:** Pass  
**Статус:** актуален

**Создать пропуск для возврата**

## Параметры

Параметров нет.

## Тело запроса

Схема: `arrivalpassArrivalPassCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| arrival_passes | array<arrivalpassArrivalPassCreateRequestArrivalPass> | да | Список пропусков. |
| arrival_passes[].arrival_time | string (date-time) | да | Время прибытия в формате UTC. В это время пропуск начнёт действовать. |
| arrival_passes[].driver_name | string | да | ФИО водителя. |
| arrival_passes[].driver_phone | string | да | Номер телефона водителя. |
| arrival_passes[].dropoff_point_id | integer (int64) | да | Идентификатор склада, на который оформляется пропуск. |
| arrival_passes[].vehicle_license_plate | string | да | Номер автомобиля. |
| arrival_passes[].vehicle_model | string | да | Модель автомобиля. |
| arrival_passes[].warehouse_id | integer (int64) | да | Идентификатор склада продавца. Можно получить с помощью метода [/v1/warehouse/list](#operation/WarehouseAPI_WarehouseList). |

## Ответы

### 200 — Пропуск создан

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| arrival_pass_ids | array<string> |  | Идентификаторы пропусков. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
