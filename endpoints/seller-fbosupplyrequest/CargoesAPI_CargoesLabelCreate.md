---
spec: seller
path: /v1/cargoes-label/create
method: POST
operation_id: CargoesAPI_CargoesLabelCreate
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/cargoes-label/create

**operationId:** `CargoesAPI_CargoesLabelCreate`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Сгенерировать этикетки для грузомест**

Используйте метод, чтобы сгенерировать этикетки для грузомест из заявки на поставку.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1CargoesLabelCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cargoes | array<v1CargoesLabelCreateRequestCargo> |  | Информация о грузоместах. |
| cargoes[].cargo_id | integer (int64) |  | Идентификатор грузоместа. |
| supply_id | integer (int64) | да | Идентификатор поставки. |

## Ответы

### 200 — Результат запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string |  | Идентификатор операции. |
| errors.error_reasons | array<v1CargoesLabelCreateErrorsErrorReason> |  | Причина ошибки: - `INVALID_STATE` — недопустимое состояние поставки. - `OPERATION_NOT_FOUND` — операция не найдена. - `OPERATION_FAILED` — операция завершилась с ошибкой. - `SUPPLY_NOT_BELONG_CONTRACTOR` — контрагент не соответствует поставке. - `SUPPLY_NOT_BELONG_COMPANY` — компания не соответствует поставке. - `SUPPLY_IS_EMPTY` — поставка без грузомест. - `CARGOES_NOT_FOUND` — грузоместа не найдены. |
| errors.error_reasons | array<v1CargoesLabelCreateErrorsErrorReason> |  | Причина ошибки: - `INVALID_STATE` — недопустимое состояние поставки. - `OPERATION_NOT_FOUND` — операция не найдена. - `OPERATION_FAILED` — операция завершилась с ошибкой. - `SUPPLY_NOT_BELONG_CONTRACTOR` — контрагент не соответствует поставке. - `SUPPLY_NOT_BELONG_COMPANY` — компания не соответствует поставке. - `SUPPLY_IS_EMPTY` — поставка без грузомест. - `CARGOES_NOT_FOUND` — грузоместа не найдены. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
