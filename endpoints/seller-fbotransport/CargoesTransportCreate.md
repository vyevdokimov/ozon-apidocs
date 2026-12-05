---
spec: seller
path: /v1/cargoes/transport/create
method: POST
operation_id: CargoesTransportCreate
tags: [FBOTransport]
deprecated: false
---

# POST /v1/cargoes/transport/create

**operationId:** `CargoesTransportCreate`  
**Теги:** FBOTransport  
**Статус:** актуален

**Создать транспортное грузоместо**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `cargoes.v1.CargoesTransportCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_id | integer (int64) | да | Идентификатор поставки. Получите значение параметра методом [/v3/supply-order/get](#operation/SupplyOrderGet). |
| transport_cargoes | array<cargoes.v1.CargoesTransportCreateRequest.TransportCargoes> | да | Количество транспортных грузомест по типам. |
| transport_cargoes[].count | integer (int32) | да | Количество транспортных грузомест. |
| transport_cargoes[].type | object (cargoes.v1.CargoesTransportCreateRequest.TransportCargoes.Type.Enum) | да |  |

## Ответы

### 200 — Транспортное грузоместо создано

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<cargoes.v1.CargoesTransportCreateResponse.ErrorReasons.Enum> |  | Ошибки при создании транспортных грузомест: - `SUPPLY_NOT_FOUND` — поставка не найдена; - `WAREHOUSE_LIMITS_EXCEED` — превышены лимиты склада; - `SUPPLY_DOES_NOT_BELONG_TO_THE_CONTRACTOR` — заявка на поставку не принадлежит юридическому лицу; - `SUPPLY_DOES_NOT_BELONG_TO_THE_COMPANY` — заявка на поставку не принадлежит продавцу; - `PALLET_SUPPLY_CONTAINS_BOXES` — палетная поставка не может содержать коробки; - `SUPPLY_CARGOES_IS_FINALIZED` — нельзя редактировать заявку на поставку; - `SUPPLY_CARGOES_LOCKED` — другой процесс блокирует редактирование грузомест поставки; - `OPERATION_NOT_FOUND` … |
| error_reasons | array<cargoes.v1.CargoesTransportCreateResponse.ErrorReasons.Enum> |  | Ошибки при создании транспортных грузомест: - `SUPPLY_NOT_FOUND` — поставка не найдена; - `WAREHOUSE_LIMITS_EXCEED` — превышены лимиты склада; - `SUPPLY_DOES_NOT_BELONG_TO_THE_CONTRACTOR` — заявка на поставку не принадлежит юридическому лицу; - `SUPPLY_DOES_NOT_BELONG_TO_THE_COMPANY` — заявка на поставку не принадлежит продавцу; - `PALLET_SUPPLY_CONTAINS_BOXES` — палетная поставка не может содержать коробки; - `SUPPLY_CARGOES_IS_FINALIZED` — нельзя редактировать заявку на поставку; - `SUPPLY_CARGOES_LOCKED` — другой процесс блокирует редактирование грузомест поставки; - `OPERATION_NOT_FOUND` … |
| operation_id | string |  | Идентификатор операции. Получите статус операции методом [/v1/cargoes/transport/create/status](#operation/CargoesTransportCreateStatus). |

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
