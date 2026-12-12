---
spec: seller
path: /v1/supply-order/pass/status
method: POST
operation_id: SupplyOrderAPI_SupplyOrderPassStatus
tags: [FBO]
deprecated: false
---

# POST /v1/supply-order/pass/status

**operationId:** `SupplyOrderAPI_SupplyOrderPassStatus`  
**Теги:** FBO  
**Статус:** актуален

**Статус ввода данных о водителе и автомобиле**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SupplyOrderPassStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string | да | Идентификатор операции. |

## Ответы

### 200 — Статус

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors | array<v1SetVehicleError> |  | Причина ошибки: - `UNSPECIFIED` — статус не указан; - `INVALID_ORDER_STATE` — неверный статус заявки; - `VEHICLE_NOT_REQUIRED` — указывать данные автомобиля необязательно; - `ORDER_NOT_BELONG_CONTRACTOR` — заявка создана другим юридическим лицом, работать с ней не получится; - `ORDER_NOT_BELONG_COMPANY` — заявка не принадлежит вашему кабинету, работать с ней не получится. |
| errors | array<v1SetVehicleError> |  | Причина ошибки: - `UNSPECIFIED` — статус не указан; - `INVALID_ORDER_STATE` — неверный статус заявки; - `VEHICLE_NOT_REQUIRED` — указывать данные автомобиля необязательно; - `ORDER_NOT_BELONG_CONTRACTOR` — заявка создана другим юридическим лицом, работать с ней не получится; - `ORDER_NOT_BELONG_COMPANY` — заявка не принадлежит вашему кабинету, работать с ней не получится. |
| result | object (v1SupplyOrderPassStatusResponseStatus) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
