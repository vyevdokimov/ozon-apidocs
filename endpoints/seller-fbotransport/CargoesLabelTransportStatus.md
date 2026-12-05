---
spec: seller
path: /v1/cargoes/label/transport/status
method: POST
operation_id: CargoesLabelTransportStatus
tags: [FBOTransport]
deprecated: false
---

# POST /v1/cargoes/label/transport/status

**operationId:** `CargoesLabelTransportStatus`  
**Теги:** FBOTransport  
**Статус:** актуален

**Получить статус генерации этикеток транспортных грузомест по идентификатору грузоместа**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `cargoes.v1.CargoesLabelTransportStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string |  | Идентификатор операции из метода [/v1/cargoes/label/transport/create](#operation/CargoesLabelTransportCreate). |

## Ответы

### 200 — Статус

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<cargoes.v1.CargoesLabelTransportStatusResponse.ErrorReasons.Enum> |  | Ошибки при генерации этикеток транспортных грузомест: - `INVALID_STATE` — недопустимое состояние поставки; - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — операция завершилась с ошибкой; - `SUPPLY_NOT_BELONG_CONTRACTOR` — поставка не принадлежит юридическому лицу; - `SUPPLY_NOT_BELONG_COMPANY` — заявка на поставку не принадлежит продавцу; - `SUPPLY_IS_EMPTY` — в поставке нет грузомест; - `CARGOES_NOT_FOUND` — грузоместа не найдены. |
| error_reasons | array<cargoes.v1.CargoesLabelTransportStatusResponse.ErrorReasons.Enum> |  | Ошибки при генерации этикеток транспортных грузомест: - `INVALID_STATE` — недопустимое состояние поставки; - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — операция завершилась с ошибкой; - `SUPPLY_NOT_BELONG_CONTRACTOR` — поставка не принадлежит юридическому лицу; - `SUPPLY_NOT_BELONG_COMPANY` — заявка на поставку не принадлежит продавцу; - `SUPPLY_IS_EMPTY` — в поставке нет грузомест; - `CARGOES_NOT_FOUND` — грузоместа не найдены. |
| result.file_url | string |  | Ссылка на PDF-файл с этикетками. |
| status | object (cargoes.v1.CargoesLabelTransportStatusResponse.Status.Enum) |  |  |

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
