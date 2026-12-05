---
spec: seller
path: /v1/cargoes/transport/bind
method: POST
operation_id: CargoesTransportBind
tags: [FBOTransport]
deprecated: false
---

# POST /v1/cargoes/transport/bind

**operationId:** `CargoesTransportBind`  
**Теги:** FBOTransport  
**Статус:** актуален

**Связать или отвязать грузоместа и транспортные грузоместа**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `cargoes.v1.CargoesTransportBindRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cargoes_unbind_transport_cargoes | array<string> |  | Идентификаторы транспортных грузомест, которые надо отвязать. |
| supply_id | integer (int64) | да | Идентификатор поставки. Получите значение параметра методом [/v3/supply-order/get](#operation/SupplyOrderGet). |
| transport_cargo_bind | array<cargoes.v1.CargoesTransportBindRequest.TransportCargoBind> |  | Идентификаторы грузомест и транспортных грузомест, которые надо связать. |
| transport_cargo_bind[].cargo_ids | array<string> | да | Идентификаторы грузомест. |
| transport_cargo_bind[].transport_cargo_id | integer (int64) | да | Идентификатор транспортного грузоместа. |

## Ответы

### 200 — Грузоместа связаны или отвязаны

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<cargoes.v1.CargoesTransportBindResponse.ErrorReasons.Enum> |  | Ошибки связывания или отвязывания грузомест: - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — операция завершилась с ошибкой; - `SUPPLY_NOT_FOUND` — поставка не найдена; - `SUPPLY_DOES_NOT_BELONG_TO_COMPANY` — заявка на поставку не принадлежит продавцу; - `SUPPLY_DOES_NOT_BELONG_TO_CONTRACTOR` — поставка не принадлежит юридическому лицу; - `TRANSPORT_CARGOES_NOT_ENABLED_FOR_SUPPLY` — для поставки не включены транспортные грузоместа; - `INVALID_SUPPLY_STATE` — неверный статус поставки; - `SUPPLY_IS_FINALIZED` — нельзя редактировать поставку; - `CARGO_IDS_NOT_FOUND` — грузо… |
| error_reasons | array<cargoes.v1.CargoesTransportBindResponse.ErrorReasons.Enum> |  | Ошибки связывания или отвязывания грузомест: - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — операция завершилась с ошибкой; - `SUPPLY_NOT_FOUND` — поставка не найдена; - `SUPPLY_DOES_NOT_BELONG_TO_COMPANY` — заявка на поставку не принадлежит продавцу; - `SUPPLY_DOES_NOT_BELONG_TO_CONTRACTOR` — поставка не принадлежит юридическому лицу; - `TRANSPORT_CARGOES_NOT_ENABLED_FOR_SUPPLY` — для поставки не включены транспортные грузоместа; - `INVALID_SUPPLY_STATE` — неверный статус поставки; - `SUPPLY_IS_FINALIZED` — нельзя редактировать поставку; - `CARGO_IDS_NOT_FOUND` — грузо… |
| operation_id | string |  | Идентификатор операции. Получите статус операции методом [/v1/cargoes/transport/bind/status](#operation/CargoesTransportBindStatus). |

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
