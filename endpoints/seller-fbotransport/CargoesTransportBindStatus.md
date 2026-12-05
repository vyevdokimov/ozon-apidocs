---
spec: seller
path: /v1/cargoes/transport/bind/status
method: POST
operation_id: CargoesTransportBindStatus
tags: [FBOTransport]
deprecated: false
---

# POST /v1/cargoes/transport/bind/status

**operationId:** `CargoesTransportBindStatus`  
**Теги:** FBOTransport  
**Статус:** актуален

**Получить статус связывания или отвязывания грузомест и транспортных грузомест**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `cargoes.v1.CargoesTransportBindStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string | да | Идентификатор операции из метода [/v1/cargoes/transport/bind](#operation/CargoesTransportBind). |

## Ответы

### 200 — Статус

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<cargoes.v1.CargoesTransportBindStatusResponse.ErrorReasons.Enum> |  | Ошибки связывания или отвязывания грузомест: - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — операция завершилась с ошибкой; - `SUPPLY_NOT_FOUND` — поставка не найдена; - `SUPPLY_DOES_NOT_BELONG_TO_COMPANY` — заявка на поставку не принадлежит продавцу; - `SUPPLY_DOES_NOT_BELONG_TO_CONTRACTOR` — поставка не принадлежит юридическому лицу; - `TRANSPORT_CARGOES_NOT_ENABLED_FOR_SUPPLY` — для поставки не включены транспортные грузоместа; - `INVALID_SUPPLY_STATE` — неверный статус поставки; - `SUPPLY_IS_FINALIZED` — нельзя редактировать поставку; - `CARGO_IDS_NOT_FOUND` — грузо… |
| error_reasons | array<cargoes.v1.CargoesTransportBindStatusResponse.ErrorReasons.Enum> |  | Ошибки связывания или отвязывания грузомест: - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — операция завершилась с ошибкой; - `SUPPLY_NOT_FOUND` — поставка не найдена; - `SUPPLY_DOES_NOT_BELONG_TO_COMPANY` — заявка на поставку не принадлежит продавцу; - `SUPPLY_DOES_NOT_BELONG_TO_CONTRACTOR` — поставка не принадлежит юридическому лицу; - `TRANSPORT_CARGOES_NOT_ENABLED_FOR_SUPPLY` — для поставки не включены транспортные грузоместа; - `INVALID_SUPPLY_STATE` — неверный статус поставки; - `SUPPLY_IS_FINALIZED` — нельзя редактировать поставку; - `CARGO_IDS_NOT_FOUND` — грузо… |
| status | object (cargoes.v1.CargoesTransportBindStatusResponse.Status.Enum) |  |  |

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
