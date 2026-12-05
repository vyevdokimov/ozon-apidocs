---
spec: seller
path: /v2/cargoes/create/info
method: POST
operation_id: CargoesCreateInfoV2
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v2/cargoes/create/info

**operationId:** `CargoesCreateInfoV2`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Получить информацию по установке грузомест**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1721-Novyi-metod-dlia-peredachi-offer-id-pri-ustanovke-GM) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2CargoesCreateInfoV2Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string | да | Идентификатор операции. |

## Ответы

### 200 — Результат запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors.error_reasons | array<CargoesCreateErrorsReasonEnum> |  | Причина ошибки: - `INVALID_STATE` — недопустимое состояние поставки; - `VALIDATION_FAILED` — ошибки валидации; - `WAREHOUSE_LIMITS_EXCEED` — превышены лимиты склада; - `SUPPLY_NOT_BELONG_CONTRACTOR` — поставка не относится к указанному контрагенту; - `SUPPLY_NOT_BELONG_COMPANY` — поставка не относится к указанной компании; - `IS_FINALIZED` — редактирование поставки недоступно; - `SKU_DISTRIBUTION_DISABLED` — распределение состава недоступно; - `SUPPLY_IS_NOT_EMPTY` — поставка содержит распределение состава; - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — ошибка при обраб… |
| errors.error_reasons | array<CargoesCreateErrorsReasonEnum> |  | Причина ошибки: - `INVALID_STATE` — недопустимое состояние поставки; - `VALIDATION_FAILED` — ошибки валидации; - `WAREHOUSE_LIMITS_EXCEED` — превышены лимиты склада; - `SUPPLY_NOT_BELONG_CONTRACTOR` — поставка не относится к указанному контрагенту; - `SUPPLY_NOT_BELONG_COMPANY` — поставка не относится к указанной компании; - `IS_FINALIZED` — редактирование поставки недоступно; - `SKU_DISTRIBUTION_DISABLED` — распределение состава недоступно; - `SUPPLY_IS_NOT_EMPTY` — поставка содержит распределение состава; - `OPERATION_NOT_FOUND` — операция не найдена; - `OPERATION_FAILED` — ошибка при обраб… |
| errors.items_validation | array<CargoesCreateV2ErrorsItemValidation> |  | Ошибки валидации. |
| errors.items_validation[].cargo_key | string |  | Ключ грузоместа. |
| errors.items_validation[].item | string |  | Штрихкод или артикул товара. |
| errors.items_validation[].quant | integer (int32) |  | Размер кванта. |
| errors.items_validation[].type | object (ItemValidationErrorType) |  |  |
| result.cargoes | array<ResultCargo> |  | Информация о грузоместах. |
| result.cargoes[].key | string |  | Ключ грузоместа. |
| result.cargoes[].value | object (CargoValue) |  |  |
| status | object (CargoesCreateInfoV2ResponseStatusEnum) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
