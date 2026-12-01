---
spec: seller
path: /v1/return/pass/update
method: POST
operation_id: returnPassUpdate
tags: [Pass]
deprecated: false
---

# POST /v1/return/pass/update

**operationId:** `returnPassUpdate`  
**Теги:** Pass  
**Статус:** актуален

**Обновить пропуск для возврата**

## Параметры

Параметров нет.

## Тело запроса

Схема: `arrivalpassArrivalPassUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| arrival_passes | array<arrivalpassArrivalPassUpdateRequestArrivalPass> | да | Список пропусков. |
| arrival_passes[].arrival_pass_id | integer (int64) | да | Идентификатор пропуска. |
| arrival_passes[].arrival_time | string (date-time) | да | Время прибытия в формате UTC. В это время начнёт действовать пропуск. Чтобы изменить время прибытия, используйте метод [/v1/carriage/pass/update](#operation/carriagePassUpdate). |
| arrival_passes[].driver_name | string | да | ФИО водителя. |
| arrival_passes[].driver_phone | string | да | Номер телефона водителя. |
| arrival_passes[].vehicle_license_plate | string | да | Номер автомобиля. |
| arrival_passes[].vehicle_model | string | да | Модель автомобиля. |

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
