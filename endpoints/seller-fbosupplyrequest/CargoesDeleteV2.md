---
spec: seller
path: /v2/cargoes/delete
method: POST
operation_id: CargoesDeleteV2
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v2/cargoes/delete

**operationId:** `CargoesDeleteV2`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Удалить грузоместа и транспортные грузоместа в заявке на поставку**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `cargoes.v2.CargoesDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cargo_ids | array<string> |  | Список идентификаторов грузомест, которые нужно удалить. |
| supply_id | integer (int64) | да | Идентификатор поставки. Получите значение параметра методом [/v3/supply-order/get](#operation/SupplyOrderGet). |
| transport_cargo_deletion_type | object (cargoes.v2.CargoesDeleteRequest.TransportCargoDeletionType.Enum) | да |  |
| transport_cargo_ids | array<string> |  | Список идентификаторов транспортных грузомест, которые нужно удалить. |

## Ответы

### 200 — Грузоместа и транспортные грузоместа удалены

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors.cargo_error_reasons | array<cargoes.v2.CargoesDeleteResponse.Errors.CargoErrorReasons> |  | Ошибки при удалении грузомест. |
| errors.cargo_error_reasons[].cargo_id | integer (int64) |  | Идентификатор грузоместа. |
| errors.cargo_error_reasons[].error_reasons | array<cargoes.v2.CargoesDeleteResponse.Errors.CargoErrorReasons.ErrorReasons.Enum> |  | Список ошибок грузоместа: - `UNSPECIFIED` — не определена; - `CARGO_NOT_FOUND` — грузоместо не найдено. |
| errors.supply_error_reasons | array<cargoes.v2.CargoesDeleteResponse.Errors.SupplyErrorReasons.Enum> |  | Ошибки поставки: - `UNSPECIFIED` — не определена; - `SUPPLY_NOT_FOUND` — поставка не найдена; - `CANT_DELETE_ALL_CARGOES` — нельзя удалять все грузоместа; - `SUPPLY_DOES_NOT_BELONG_TO_THE_CONTRACTOR` — не принадлежит вашему юридическому лицу; - `SUPPLY_DOES_NOT_BELONG_TO_THE_COMPANY` — не принадлежит вашему кабинету; - `SUPPLY_CARGOES_IS_FINALIZED` — грузоместа поставки нельзя редактировать; - `SUPPLY_CARGOES_LOCKED` — другой процесс блокирует редактирование грузомест поставки; - `OPERATION_NOT_FOUND` — операция не найдена; - `ETTN_IS_UPLOADED` — электронная ТТН загружена; - `CANT_DELETE_ALL_… |
| errors.supply_error_reasons | array<cargoes.v2.CargoesDeleteResponse.Errors.SupplyErrorReasons.Enum> |  | Ошибки поставки: - `UNSPECIFIED` — не определена; - `SUPPLY_NOT_FOUND` — поставка не найдена; - `CANT_DELETE_ALL_CARGOES` — нельзя удалять все грузоместа; - `SUPPLY_DOES_NOT_BELONG_TO_THE_CONTRACTOR` — не принадлежит вашему юридическому лицу; - `SUPPLY_DOES_NOT_BELONG_TO_THE_COMPANY` — не принадлежит вашему кабинету; - `SUPPLY_CARGOES_IS_FINALIZED` — грузоместа поставки нельзя редактировать; - `SUPPLY_CARGOES_LOCKED` — другой процесс блокирует редактирование грузомест поставки; - `OPERATION_NOT_FOUND` — операция не найдена; - `ETTN_IS_UPLOADED` — электронная ТТН загружена; - `CANT_DELETE_ALL_… |
| errors.transport_cargo_error_reasons | array<cargoes.v2.CargoesDeleteResponse.Errors.TransportCargoErrorReasons> |  | Ошибки при удалении транспортных грузомест. |
| errors.transport_cargo_error_reasons[].error_reasons | array<cargoes.v2.CargoesDeleteResponse.Errors.TransportCargoErrorReasons.ErrorReasons.Enum> |  | Список ошибок транспортного грузоместа: - `UNSPECIFIED` — не определена; - `CARGO_NOT_FOUND` — транспортное грузоместо не найдено. |
| errors.transport_cargo_error_reasons[].transport_cargo_id | integer (int64) |  | Идентификатор транспортного грузоместа. |
| operation_id | string |  | Идентификатор операции. Получите статус операции методом [/v2/cargoes/delete/status](#operation/CargoesDeleteStatusV2). |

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
