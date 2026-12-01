---
spec: seller
path: /v1/cargoes/delete/status
method: POST
operation_id: CargoesAPI_CargoesDeleteStatus
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/cargoes/delete/status

**operationId:** `CargoesAPI_CargoesDeleteStatus`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Информация о статусе удаления грузоместа**

Метод для получения статуса удаления грузомест в заявке на поставку.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1CargoesDeleteStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string | да | Идентификатор операции. |

## Ответы

### 200 — Статус удаления грузоместа

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors.cargo_error_reasons | array<v1CargoesDeleteStatusResponseErrorCargoErrorReason> |  | Ошибки при удалении грузомест. |
| errors.cargo_error_reasons[].cargo_id | integer (int64) |  | Идентификатор грузоместа. |
| errors.cargo_error_reasons[].error_reasons | array<v1CargoesDeleteStatusResponseErrorCargoErrorReasonErrorReasonEnum> |  | Список ошибок грузоместа. Если значение `CARGO_NOT_FOUND`, грузоместо не найдено. |
| errors.supply_error_reasons | array<v1CargoesDeleteStatusResponseErrorSupplyErrorReasonEnum> |  | Список ошибок поставки: - `SUPPLY_NOT_FOUND` — поставка не найдена, - `CANT_DELETE_ALL_CARGOES` — нельзя удалять все грузоместа, - `SUPPLY_DOES_NOT_BELONG_TO_THE_CONTRACTOR` — не принадлежит вашему юридическому лицу, - `SUPPLY_DOES_NOT_BELONG_TO_THE_COMPANY` — не принадлежит вашему кабинету, - `SUPPLY_CARGOES_IS_FINALIZED` — грузоместа поставки нельзя редактировать, - `SUPPLY_CARGOES_LOCKED` — другой процесс блокирует редактирование грузомест поставки, - `OPERATION_NOT_FOUND` — операция не найдена. |
| errors.supply_error_reasons | array<v1CargoesDeleteStatusResponseErrorSupplyErrorReasonEnum> |  | Список ошибок поставки: - `SUPPLY_NOT_FOUND` — поставка не найдена, - `CANT_DELETE_ALL_CARGOES` — нельзя удалять все грузоместа, - `SUPPLY_DOES_NOT_BELONG_TO_THE_CONTRACTOR` — не принадлежит вашему юридическому лицу, - `SUPPLY_DOES_NOT_BELONG_TO_THE_COMPANY` — не принадлежит вашему кабинету, - `SUPPLY_CARGOES_IS_FINALIZED` — грузоместа поставки нельзя редактировать, - `SUPPLY_CARGOES_LOCKED` — другой процесс блокирует редактирование грузомест поставки, - `OPERATION_NOT_FOUND` — операция не найдена. |
| status | object (CargoesDeleteStatusResponseStatusEnum) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
