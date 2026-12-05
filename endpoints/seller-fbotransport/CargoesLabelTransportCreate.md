---
spec: seller
path: /v1/cargoes/label/transport/create
method: POST
operation_id: CargoesLabelTransportCreate
tags: [FBOTransport]
deprecated: false
---

# POST /v1/cargoes/label/transport/create

**operationId:** `CargoesLabelTransportCreate`  
**Теги:** FBOTransport  
**Статус:** актуален

**Сгенерировать этикетки транспортных грузомест по идентификатору грузоместа**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `cargoes.v1.CargoesLabelTransportCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_id | integer (int64) | да | Идентификатор поставки. Получите значение параметра методом [/v3/supply-order/get](#operation/SupplyOrderGet). |
| transport_cargo_ids | array<string> |  | Идентификаторы транспортных грузомест. Если ничего не передать, в ответе вернутся этикетки для всех транспортных грузомест в поставке. |

## Ответы

### 200 — Этикетки сгенерированы

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<cargoes.v1.CargoesLabelTransportCreateResponse.ErrorReasons.Enum> |  | Ошибки при генерации этикеток транспортных грузомест: - `INVALID_STATE` — недопустимое состояние поставки; - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — операция завершилась с ошибкой; - `SUPPLY_NOT_BELONG_CONTRACTOR` — поставка не принадлежит юридическому лицу; - `SUPPLY_NOT_BELONG_COMPANY` — заявка на поставку не принадлежит продавцу; - `SUPPLY_IS_EMPTY` — в поставке нет грузомест; - `CARGOES_NOT_FOUND` — грузоместа не найдены. |
| error_reasons | array<cargoes.v1.CargoesLabelTransportCreateResponse.ErrorReasons.Enum> |  | Ошибки при генерации этикеток транспортных грузомест: - `INVALID_STATE` — недопустимое состояние поставки; - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — операция завершилась с ошибкой; - `SUPPLY_NOT_BELONG_CONTRACTOR` — поставка не принадлежит юридическому лицу; - `SUPPLY_NOT_BELONG_COMPANY` — заявка на поставку не принадлежит продавцу; - `SUPPLY_IS_EMPTY` — в поставке нет грузомест; - `CARGOES_NOT_FOUND` — грузоместа не найдены. |
| operation_id | string |  | Идентификатор операции. Получите статус операции методом [/v1/cargoes/label/transport-by-order/status](#operation/CargoesLabelTransportStatus). |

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
