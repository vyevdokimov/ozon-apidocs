---
spec: seller
path: /v1/supply-order/content/update
method: POST
operation_id: SupplyOrderAPI_SupplyOrderContentUpdate
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/supply-order/content/update

**operationId:** `SupplyOrderAPI_SupplyOrderContentUpdate`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Редактирование товарного состава**

Метод для редактирования товарного состава в заявке на поставку. Чтобы проверить статус редактирования, используйте метод [/v1/supply-order/content/update/status](#operation/SupplyOrderAPI_SupplyOrderContentUpdateStatus).

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1SupplyOrderContentUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<v1SupplyOrderContentUpdateRequestItem> | да | Новый товарный состав заявки на поставку. Максимум 5000 товаров. |
| items[].quant | integer (int32) | да | Размер кванта. |
| items[].quantity | integer (int32) | да | Количество товара. |
| items[].sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |
| order_id | integer (int64) | да | Идентификатор заявки на поставку. |
| supply_id | integer (int64) | да | Идентификатор поставки. |

## Ответы

### 200 — Товарный состав обновлён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors | array<v1SupplyOrderContentUpdateResponseErrorEnum> |  | Ошибки при редактировании товарного состава: - `INVALID_DRAFT_BUNDLE_ID`, `SOME_SERVICE_ERROR`, `ORDER_IS_NOT_FOUND`, `SUPPLY_IS_NOT_FOUND`, `SUPPLY_DOES_NOT_BELONGS_TO_ORDER` — ошибка при редактировании поставки. - `HAS_UTD`, `UTD_IS_UPLOADED` — документы в системе ЭДО не удалены. Аннулируйте документы в системе ЭДО. Когда отредактируете состав, сформируйте и подпишите новые документы. - `ORDER_SKU_LIMIT` — количество товаров в поставке должно быть меньше или равно 5000. - `SAME_SKU` — товарный состав поставки остался прежним. - `SUPPLY_LOCKED` — обновление товарного состава в процессе, попр… |
| errors | array<v1SupplyOrderContentUpdateResponseErrorEnum> |  | Ошибки при редактировании товарного состава: - `INVALID_DRAFT_BUNDLE_ID`, `SOME_SERVICE_ERROR`, `ORDER_IS_NOT_FOUND`, `SUPPLY_IS_NOT_FOUND`, `SUPPLY_DOES_NOT_BELONGS_TO_ORDER` — ошибка при редактировании поставки. - `HAS_UTD`, `UTD_IS_UPLOADED` — документы в системе ЭДО не удалены. Аннулируйте документы в системе ЭДО. Когда отредактируете состав, сформируйте и подпишите новые документы. - `ORDER_SKU_LIMIT` — количество товаров в поставке должно быть меньше или равно 5000. - `SAME_SKU` — товарный состав поставки остался прежним. - `SUPPLY_LOCKED` — обновление товарного состава в процессе, попр… |
| operation_id | string |  | Идентификатор операции. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
