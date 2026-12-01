---
spec: seller
path: /v1/carriage/pass/update
method: POST
operation_id: carriagePassUpdate
tags: [Pass]
deprecated: false
---

# POST /v1/carriage/pass/update

**operationId:** `carriagePassUpdate`  
**Теги:** Pass  
**Статус:** актуален

**Обновить пропуск**

## Параметры

Параметров нет.

## Тело запроса

Схема: `sellerSellerAPIArrivalPassUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| arrival_passes | array<sellerSellerAPIArrivalPassUpdateRequestArrivalPass> | да | Список пропусков. |
| arrival_passes[].driver_name | string | да | ФИО водителя. |
| arrival_passes[].driver_phone | string | да | Номер телефона водителя. |
| arrival_passes[].id | integer (int64) | да | Идентификатор пропуска. |
| arrival_passes[].vehicle_license_plate | string | да | Номер автомобиля. |
| arrival_passes[].vehicle_model | string | да | Модель автомобиля. |
| arrival_passes[].with_returns | boolean |  | `true`, если будете вывозить возвраты. По умолчанию — `false`. |
| carriage_id | integer (int64) | да | Идентификатор перевозки. |

## Ответы

### 200 — Пропуск обновлён


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
