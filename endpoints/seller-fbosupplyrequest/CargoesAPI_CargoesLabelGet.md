---
spec: seller
path: /v1/cargoes-label/get
method: POST
operation_id: CargoesAPI_CargoesLabelGet
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/cargoes-label/get

**operationId:** `CargoesAPI_CargoesLabelGet`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Получить идентификатор этикетки для грузомест**

Возвращает статус формирования этикеток и ссылку на PDF-файл с ними.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1CargoesLabelGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string | да | Идентификатор операции. |

## Ответы

### 200 — Этикетка для грузомест

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.file_guid | string |  | Идентификатор для получения файла с этикетками. |
| result.file_url | string |  | Ссылка на PDF-файл с этикетками. |
| status | object (v1CargoesLabelGetResponseStatus) |  |  |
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
