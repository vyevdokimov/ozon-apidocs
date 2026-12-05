---
spec: seller
path: /v1/cargoes/label/transport-by-order/create
method: POST
operation_id: CargoesLabelTransportByOrderCreate
tags: [FBOTransport]
deprecated: false
---

# POST /v1/cargoes/label/transport-by-order/create

**operationId:** `CargoesLabelTransportByOrderCreate`  
**Теги:** FBOTransport  
**Статус:** актуален

**Сгенерировать этикетки для транспортных грузомест по идентификатору поставки**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `cargoes.v1.CargoesLabelTransportByOrderCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_id | integer (int64) | да | Идентификатор поставки. Получите значение параметра методом [/v3/supply-order/get](#operation/SupplyOrderGet). |

## Ответы

### 200 — Этикетки сгенерированы

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<cargoes.v1.CargoesLabelTransportByOrderCreateResponse.ErrorReasons.Enum> |  | Ошибки при генерации этикеток транспортных грузомест: - `ORDER_NOT_FOUND` — заявка не найдена; - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — операция завершилась с ошибкой; - `ALL_SUPPLIES_SKIPPED` — нет этикеток для поставок; - `LABELS_COUNT_EXCEED` — превышено количество генерируемых этикеток; - `UNDEFINED` — неизвестная ошибка. |
| error_reasons | array<cargoes.v1.CargoesLabelTransportByOrderCreateResponse.ErrorReasons.Enum> |  | Ошибки при генерации этикеток транспортных грузомест: - `ORDER_NOT_FOUND` — заявка не найдена; - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — операция завершилась с ошибкой; - `ALL_SUPPLIES_SKIPPED` — нет этикеток для поставок; - `LABELS_COUNT_EXCEED` — превышено количество генерируемых этикеток; - `UNDEFINED` — неизвестная ошибка. |
| operation_id | string |  | Идентификатор операции. Получите статус операции методом [/v1/cargoes/label/transport-by-order/status](#operation/CargoesLabelTransportByOrderStatus). |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
