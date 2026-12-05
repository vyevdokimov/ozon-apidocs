---
spec: seller
path: /v1/cargoes/label/transport-by-order/status
method: POST
operation_id: CargoesLabelTransportByOrderStatus
tags: [FBOTransport]
deprecated: false
---

# POST /v1/cargoes/label/transport-by-order/status

**operationId:** `CargoesLabelTransportByOrderStatus`  
**Теги:** FBOTransport  
**Статус:** актуален

**Получить статус генерации этикеток для транспортных грузомеcт по идентификатору поставки**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `cargoes.v1.CargoesLabelTransportByOrderStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string | да | Идентификатор операции из метода [/v1/cargoes/label/transport-by-order/create](#operation/CargoesLabelTransportByOrderCreate). |

## Ответы

### 200 — Статус

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<cargoes.v1.CargoesLabelTransportByOrderStatusResponse.ErrorReasons.Enum> |  | Ошибки при генерации этикеток транспортных грузомест: - `ORDER_NOT_FOUND` — заявка не найдена; - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — операция завершилась с ошибкой; - `ALL_SUPPLIES_SKIPPED` — нет этикеток для поставок; - `LABELS_COUNT_EXCEED` — превышено количество генерируемых этикеток; - `UNDEFINED` — неизвестная ошибка. |
| error_reasons | array<cargoes.v1.CargoesLabelTransportByOrderStatusResponse.ErrorReasons.Enum> |  | Ошибки при генерации этикеток транспортных грузомест: - `ORDER_NOT_FOUND` — заявка не найдена; - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — операция завершилась с ошибкой; - `ALL_SUPPLIES_SKIPPED` — нет этикеток для поставок; - `LABELS_COUNT_EXCEED` — превышено количество генерируемых этикеток; - `UNDEFINED` — неизвестная ошибка. |
| result.file_url | string |  | Ссылка на PDF-файл с этикетками. |
| result.skipped_supplies_ids | array<string> |  | Поставки, по которым не сгенерированы этикетки. |
| status | object (cargoes.v1.CargoesLabelTransportByOrderStatusResponse.Status.Enum) |  |  |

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
