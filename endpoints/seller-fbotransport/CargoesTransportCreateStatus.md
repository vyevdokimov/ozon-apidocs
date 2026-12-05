---
spec: seller
path: /v1/cargoes/transport/create/status
method: POST
operation_id: CargoesTransportCreateStatus
tags: [FBOTransport]
deprecated: false
---

# POST /v1/cargoes/transport/create/status

**operationId:** `CargoesTransportCreateStatus`  
**Теги:** FBOTransport  
**Статус:** актуален

**Получить статус создания транспортного грузоместа**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `cargoes.v1.CargoesTransportCreateStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string |  | Идентификатор операции из метода [/v1/cargoes/transport/create](#operation/CargoesTransportCreate). |

## Ответы

### 200 — Статус

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<cargoes.v1.CargoesTransportCreateStatusResponse.ErrorReasons.Enum> |  | Ошибки при создании транспортных грузомест: - `SUPPLY_NOT_FOUND` — поставка не найдена; - `WAREHOUSE_LIMITS_EXCEED` — превышены лимиты склада; - `SUPPLY_DOES_NOT_BELONG_TO_THE_CONTRACTOR` — заявка на поставку не принадлежит юридическому лицу; - `SUPPLY_DOES_NOT_BELONG_TO_THE_COMPANY` — заявка на поставку не принадлежит продавцу; - `PALLET_SUPPLY_CONTAINS_BOXES` — палетная поставка не может содержать коробки; - `SUPPLY_CARGOES_IS_FINALIZED` — нельзя редактировать заявку на поставку; - `SUPPLY_CARGOES_LOCKED` — другой процесс блокирует редактирование грузомест поставки; - `OPERATION_NOT_FOUND` … |
| error_reasons | array<cargoes.v1.CargoesTransportCreateStatusResponse.ErrorReasons.Enum> |  | Ошибки при создании транспортных грузомест: - `SUPPLY_NOT_FOUND` — поставка не найдена; - `WAREHOUSE_LIMITS_EXCEED` — превышены лимиты склада; - `SUPPLY_DOES_NOT_BELONG_TO_THE_CONTRACTOR` — заявка на поставку не принадлежит юридическому лицу; - `SUPPLY_DOES_NOT_BELONG_TO_THE_COMPANY` — заявка на поставку не принадлежит продавцу; - `PALLET_SUPPLY_CONTAINS_BOXES` — палетная поставка не может содержать коробки; - `SUPPLY_CARGOES_IS_FINALIZED` — нельзя редактировать заявку на поставку; - `SUPPLY_CARGOES_LOCKED` — другой процесс блокирует редактирование грузомест поставки; - `OPERATION_NOT_FOUND` … |
| result.transport_cargoes | array<cargoes.v1.CargoesTransportCreateStatusResponse.Result.TransportCargoes> |  | Информация о созданных транспортных грузоместах. |
| result.transport_cargoes[].id | integer (int64) |  | Идентификатор транспортного грузоместа. |
| result.transport_cargoes[].type | object (cargoes.v1.CargoesTransportCreateStatusResponse.Result.TransportCargoes.Type.Enum) |  |  |
| status | object (cargoes.v1.CargoesTransportCreateStatusResponse.Status.Enum) |  |  |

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
