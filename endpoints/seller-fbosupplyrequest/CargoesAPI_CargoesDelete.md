---
spec: seller
path: /v1/cargoes/delete
method: POST
operation_id: CargoesAPI_CargoesDelete
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/cargoes/delete

**operationId:** `CargoesAPI_CargoesDelete`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Удалить грузоместо в заявке на поставку**

Метод для удаления грузомест в заявке на поставку. Чтобы проверить статус удаления, используйте метод [/v1/cargoes/delete/status](#operation/CargoesAPI_CargoesDeleteStatus).

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1CargoesDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cargo_ids | array<string> | да | Список идентификаторов грузомест, которые нужно удалить. Максимум 70 значений. |
| supply_id | integer (int64) | да | Идентификатор поставки. |

## Ответы

### 200 — Грузоместо удалено

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors.cargo_error_reasons | array<v1CargoesDeleteResponseErrorCargoErrorReason> |  | Ошибки при удалении грузомест. |
| errors.cargo_error_reasons[].cargo_id | integer (int64) |  | Идентификатор грузоместа. |
| errors.cargo_error_reasons[].error_reasons | array<v1CargoesDeleteResponseErrorCargoErrorReasonErrorReasonEnum> |  | Список ошибок грузоместа. Если значение `CARGO_NOT_FOUND`, грузоместо не найдено. |
| errors.supply_error_reasons | array<v1CargoesDeleteResponseErrorSupplyErrorReasonEnum> |  | Список ошибок поставки: - `SUPPLY_NOT_FOUND` — поставка не найдена, - `CANT_DELETE_ALL_CARGOES` — нельзя удалять все грузоместа, - `SUPPLY_DOES_NOT_BELONG_TO_THE_CONTRACTOR` — не принадлежит вашему юридическому лицу, - `SUPPLY_DOES_NOT_BELONG_TO_THE_COMPANY` — не принадлежит вашему кабинету, - `SUPPLY_CARGOES_IS_FINALIZED` — грузоместа поставки нельзя редактировать, - `SUPPLY_CARGOES_LOCKED` — другой процесс блокирует редактирование грузомест поставки, - `OPERATION_NOT_FOUND` — операция не найдена. |
| errors.supply_error_reasons | array<v1CargoesDeleteResponseErrorSupplyErrorReasonEnum> |  | Список ошибок поставки: - `SUPPLY_NOT_FOUND` — поставка не найдена, - `CANT_DELETE_ALL_CARGOES` — нельзя удалять все грузоместа, - `SUPPLY_DOES_NOT_BELONG_TO_THE_CONTRACTOR` — не принадлежит вашему юридическому лицу, - `SUPPLY_DOES_NOT_BELONG_TO_THE_COMPANY` — не принадлежит вашему кабинету, - `SUPPLY_CARGOES_IS_FINALIZED` — грузоместа поставки нельзя редактировать, - `SUPPLY_CARGOES_LOCKED` — другой процесс блокирует редактирование грузомест поставки, - `OPERATION_NOT_FOUND` — операция не найдена. |
| operation_id | string |  | Идентификатор операции. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
