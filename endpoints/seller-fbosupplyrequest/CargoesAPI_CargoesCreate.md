---
spec: seller
path: /v1/cargoes/create
method: POST
operation_id: CargoesAPI_CargoesCreate
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/cargoes/create

**operationId:** `CargoesAPI_CargoesCreate`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Установка грузомест**

Используйте метод, чтобы передать грузоместа и товарный состав в заявку на поставку.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1CargoesCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cargoes | array<v1CargoesCreateRequestCargo> | да | Информация о грузоместах. Вы можете передать не больше 40 палет или 30 коробок. |
| cargoes[].key | string | да | Уникальный ключ для идентификации грузоместа. |
| cargoes[].value.items | array<ValueItem> |  | Информация о товарах в грузоместе. |
| cargoes[].value.items | array<ValueItem> |  | Информация о товарах в грузоместе. |
| cargoes[].value.type | object (ValueCargoType) | да |  |
| delete_current_version | boolean |  | `true`, если нужно удалить предыдущие грузоместа. |
| supply_id | integer (int64) | да | Идентификатор поставки. Можно получить с помощью метода [/v3/supply-order/get](#operation/SupplyOrderGet). Нужное значение — в параметре ответа `orders.supplies.supply_id`. |

## Ответы

### 200 — Грузоместа установлены

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string |  | Идентификатор операции. |
| errors.error_reasons | array<CargoesCreateErrorsErrorReason> |  | Причина ошибки: - `INVALID_STATE` — недопустимое состояние поставки. - `VALIDATION_FAILED` — ошибки валидации. - `WAREHOUSE_LIMITS_EXCEED` — превышены лимиты склада. - `SUPPLY_NOT_BELONG_CONTRACTOR` — поставка не относится к указанному контрагенту. - `SUPPLY_NOT_BELONG_COMPANY` — поставка не относится к указанной компании. - `IS_FINALIZED` — редактирование поставки недоступно. - `SKU_DISTRIBUTION_DISABLED` — распределение состава недоступно. - `SUPPLY_IS_NOT_EMPTY` — поставка содержит распределение состава. - `OPERATION_NOT_FOUND` — операция не найдена. - `OPERATION_FAILED` — ошибка при обраб… |
| errors.error_reasons | array<CargoesCreateErrorsErrorReason> |  | Причина ошибки: - `INVALID_STATE` — недопустимое состояние поставки. - `VALIDATION_FAILED` — ошибки валидации. - `WAREHOUSE_LIMITS_EXCEED` — превышены лимиты склада. - `SUPPLY_NOT_BELONG_CONTRACTOR` — поставка не относится к указанному контрагенту. - `SUPPLY_NOT_BELONG_COMPANY` — поставка не относится к указанной компании. - `IS_FINALIZED` — редактирование поставки недоступно. - `SKU_DISTRIBUTION_DISABLED` — распределение состава недоступно. - `SUPPLY_IS_NOT_EMPTY` — поставка содержит распределение состава. - `OPERATION_NOT_FOUND` — операция не найдена. - `OPERATION_FAILED` — ошибка при обраб… |
| errors.items_validation | array<CargoesCreateErrorsItemValidation> |  | Ошибки валидации. |
| errors.items_validation[].barcode | string |  | Штрихкод товара. Получите методом [/v3/product/info/list](#operation/ProductAPI_GetProductInfoList). |
| errors.items_validation[].cargo_key | string |  | Ключ грузоместа. |
| errors.items_validation[].quant | integer (int32) |  | Размер кванта. |
| errors.items_validation[].type | object (ItemValidationErrorType) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
