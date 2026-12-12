---
spec: seller
path: /v1/supply-order/pass/create
method: POST
operation_id: SupplyOrderAPI_SupplyOrderPassCreate
tags: [FBO]
deprecated: false
---

# POST /v1/supply-order/pass/create

**operationId:** `SupplyOrderAPI_SupplyOrderPassCreate`  
**Теги:** FBO  
**Статус:** актуален

**Указать данные о водителе и автомобиле**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SupplyOrderPassCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_order_id | integer (int64) | да | Идентификатор заявки на поставку. |
| vehicle.driver_name | string | да | Имя водителя. |
| vehicle.driver_phone | string | да | Телефон водителя. |
| vehicle.vehicle_model | string | да | Модель автомобиля. |
| vehicle.vehicle_number | string | да | Номер автомобиля. |

## Ответы

### 200 — Данные указаны

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<v1SetVehicleError> |  | Причина ошибки: - `UNSPECIFIED` — статус заявки не указан; - `INVALID_ORDER_STATE` — неверный статус заявки; - `VEHICLE_NOT_REQUIRED` — указывать данные автомобиля необязательно; - `ORDER_NOT_BELONG_CONTRACTOR` — заявка создана другим юридическим лицом, работать с ней не получится; - `ORDER_NOT_BELONG_COMPANY` — заявка не принадлежит вашему кабинету, работать с ней не получится. |
| error_reasons | array<v1SetVehicleError> |  | Причина ошибки: - `UNSPECIFIED` — статус заявки не указан; - `INVALID_ORDER_STATE` — неверный статус заявки; - `VEHICLE_NOT_REQUIRED` — указывать данные автомобиля необязательно; - `ORDER_NOT_BELONG_CONTRACTOR` — заявка создана другим юридическим лицом, работать с ней не получится; - `ORDER_NOT_BELONG_COMPANY` — заявка не принадлежит вашему кабинету, работать с ней не получится. |
| operation_id | string |  | Идентификатор операции. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
