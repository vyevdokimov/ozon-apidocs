---
spec: seller
path: /v1/carriage/pass/create
method: POST
operation_id: carriagePassCreate
tags: [Pass]
deprecated: false
---

# POST /v1/carriage/pass/create

**operationId:** `carriagePassCreate`  
**Теги:** Pass  
**Статус:** актуален

**Создать пропуск**

Идентификатор созданного пропуска добавится к перевозке.

## Параметры

Параметров нет.

## Тело запроса

Схема: `sellerSellerAPIArrivalPassCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| arrival_passes | array<sellerSellerAPIArrivalPassCreateRequestArrivalPass> | да | Список пропусков. |
| arrival_passes[].driver_name | string | да | ФИО водителя. |
| arrival_passes[].driver_phone | string | да | Номер телефона водителя. |
| arrival_passes[].vehicle_license_plate | string | да | Номер автомобиля. |
| arrival_passes[].vehicle_model | string | да | Модель автомобиля. |
| arrival_passes[].with_returns | boolean |  | `true`, если будете вывозить возвраты. По умолчанию — `false`. |
| carriage_id | integer (int64) | да | Идентификатор перевозки. |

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
