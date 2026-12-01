---
spec: seller
path: /v1/supply-order/content/update/validation
method: POST
operation_id: SupplyOrderContentUpdateValidation
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/supply-order/content/update/validation

**operationId:** `SupplyOrderContentUpdateValidation`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Проверить новый товарный состав**

Используйте этот метод, если в [/v1/supply-order/content/update/status](#operation/SupplyOrderAPI_SupplyOrderContentUpdateStatus) вы получили ошибку `SUPPLY_CONTENT_NOT_VALID`.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1SupplyOrderContentUpdateValidationRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| new_bundle_id | string | да | Идентификатор нового товарного состава поставки. |
| supply_id | integer (int64) | да | Идентификатор поставки. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| editing_errors | array<SupplyOrderContentUpdateValidationResponseEditingErrorEnum> |  | Ошибки: - `UNSPECIFIED` — не определено. - `UNKNOWN` — неизвестный тип. - `INCORRECT_SUPPLY_STATE` — нельзя изменить поставку в этом статусе. - `DEADLINE` — нельзя изменить поставку за час до таймслота. - `UTD_IS_UPLOADED` — документы в системе ЭДО не удалены. Аннулируйте документы в системе ЭДО. Когда отредактируете состав, сформируйте и подпишите новые документы. - `STORAGE_WAREHOUSE_IS_NOT_WMS` — нельзя редактировать товарный состав. - `CONTRACT_IS_NOT_VALID_FOR_HANDLING_ORDERS` — в этом личном кабинете нельзя изменить поставку. - `SUPPLY_IS_VIRTUAL` — нельзя редактировать виртуальную пост… |
| editing_errors | array<SupplyOrderContentUpdateValidationResponseEditingErrorEnum> |  | Ошибки: - `UNSPECIFIED` — не определено. - `UNKNOWN` — неизвестный тип. - `INCORRECT_SUPPLY_STATE` — нельзя изменить поставку в этом статусе. - `DEADLINE` — нельзя изменить поставку за час до таймслота. - `UTD_IS_UPLOADED` — документы в системе ЭДО не удалены. Аннулируйте документы в системе ЭДО. Когда отредактируете состав, сформируйте и подпишите новые документы. - `STORAGE_WAREHOUSE_IS_NOT_WMS` — нельзя редактировать товарный состав. - `CONTRACT_IS_NOT_VALID_FOR_HANDLING_ORDERS` — в этом личном кабинете нельзя изменить поставку. - `SUPPLY_IS_VIRTUAL` — нельзя редактировать виртуальную пост… |
| validated_assortment.approved_items | array<SupplyOrderContentUpdateValidationResponseApprovedItems> |  | Принятые товары. |
| validated_assortment.approved_items[].barcode | string |  | Штрихкод товара. |
| validated_assortment.approved_items[].item_link | string |  | Ссылка на товар. |
| validated_assortment.approved_items[].name | string |  | Название товара. |
| validated_assortment.approved_items[].offer_id | string |  | Артикул товара. |
| validated_assortment.approved_items[].origin_quantity | integer (int32) |  | Исходное количество товара. |
| validated_assortment.approved_items[].origin_total_volume_in_litres | number (double) |  | Исходное количество товара в литрах. |
| validated_assortment.approved_items[].quant | integer (int32) |  | Количество товаров в одной упаковке. |
| validated_assortment.approved_items[].quantity | integer (int32) |  | Количество товара. |
| validated_assortment.approved_items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| validated_assortment.approved_items[].sku_quantity_limit | integer (int32) |  | Ограничение на количество товаров в одной упаковке. |
| validated_assortment.approved_items[].total_volume_in_litres | number (double) |  | Объём всех товаров в литрах. |
| validated_assortment.rejected_items | array<SupplyOrderContentUpdateValidationResponseRejectedItems> |  | Не принятые товары. |
| validated_assortment.rejected_items[].barcode | string |  | Штрихкод товара. |
| validated_assortment.rejected_items[].name | string |  | Название товара. |
| validated_assortment.rejected_items[].offer_id | string |  | Артикул товара. |
| validated_assortment.rejected_items[].origin_quantity | integer (int32) |  | Исходное количество товара. |
| validated_assortment.rejected_items[].origin_total_volume_in_litres | number (double) |  | Исходное количество товара в литрах. |
| validated_assortment.rejected_items[].quantity | integer (int32) |  | Количество товара. |
| validated_assortment.rejected_items[].rejection_reason | array<RejectedItemsRejectionReasonEnum> |  | Причина отклонения товара: - `UNSPECIFIED` — не определена; - `UNKNOWN` — неизвестный тип; - `OUT_OF_ASSORTMENT` — товара нет в ассортименте поставки; - `INVALID` — некорректные данные по товару; - `INCOMPATIBLE_WAREHOUSE` — товар нельзя поставить на выбранный склад; - `EMPTY_BARCODE` — штрихкод не указан; - `EMPTY_PS_ATTRIBUTE` — не заполнен обязательный атрибут; - `MULTIPLICITY` — количество товара не кратно упаковке; - `NO_PRICE` — цена не указана; - `INVALID_ITEM_COUNT_MAX` — превышено максимальное количество; - `INVALID_ITEM_COUNT_ZERO` — количество должно быть больше 0; - `INCOMPATIBLE_… |
| validated_assortment.rejected_items[].restrictions | object (RejectedItemsRestrictions) |  |  |
| validated_assortment.rejected_items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| validated_assortment.rejected_items[].total_volume_in_litres | number (double) |  | Объём всех товаров в литрах. |
| validated_assortment.total_approved_item_count | integer (int32) |  | Количество принятого товара. |
| validated_assortment.total_approved_quantity | integer (int32) |  | Количество единиц принятого товара. |
| validated_assortment.total_approved_volume_in_litres | number (double) |  | Количество принятого товара в литрах. |
| validated_assortment.total_rejected_item_count | integer (int32) |  | Количество не принятого товара. |
| validated_assortment.total_restricted_item_count | integer (int32) |  | Количество товара с ограничениями. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
