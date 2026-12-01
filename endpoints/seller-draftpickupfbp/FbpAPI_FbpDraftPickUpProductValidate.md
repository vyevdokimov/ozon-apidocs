---
spec: seller
path: /v1/fbp/draft/pick-up/product/validate
method: POST
operation_id: FbpAPI_FbpDraftPickUpProductValidate
tags: [DraftPickupFBP]
deprecated: false
---

# POST /v1/fbp/draft/pick-up/product/validate

**operationId:** `FbpAPI_FbpDraftPickUpProductValidate`  
**Теги:** DraftPickupFBP  
**Статус:** актуален

**Провалидировать список товаров для pick-up поставки**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpDraftPickUpProductValidateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<v1FbpDraftPickUpProductValidateRequestSkuItem> | да | Список идентификаторов товаров — SKU. |
| skus[].count | integer (int32) | да | Количество единиц товара в поставке. |
| skus[].sku | integer (int64) | да | Идентификатор товара — SKU. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Список провалидирован

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| approved_items | array<v1FbpDraftPickUpProductValidateResponseApprovedItem> |  | Подтверждённые товары. |
| approved_items[].barcode | string |  | Штрихкод. |
| approved_items[].icon_name | string |  | Ссылка на изображение товара. |
| approved_items[].name | string |  | Наименование товара. |
| approved_items[].offer_id | string |  | Артикул товара в системе продавца. |
| approved_items[].quantity | integer (int32) |  | Количество товара. |
| approved_items[].sku | integer (int64) |  | Идентификатор товара — SKU. |
| approved_items[].volume | number (double) |  | Объём товара. |
| bundle_generated | boolean |  | `true`, если проверенный список товаров создан. |
| bundle_id | string |  | Идентификатор провалидированного списка товаров. |
| rejected_items | array<v1FbpDraftPickUpProductValidateResponseRejectedItem> |  | Отклонённые товары. |
| rejected_items[].barcode | string |  | Штрихкод. |
| rejected_items[].icon_name | string |  | Ссылка на изображение товара. |
| rejected_items[].name | string |  | Наименование товара. |
| rejected_items[].offer_id | string |  | Артикул товара в системе продавца. |
| rejected_items[].quantity | integer (int32) |  | Количество товара. |
| rejected_items[].rejection_reasons | array<v1BundleItemErrorEnum> |  | Причины отклонения: - `BUNDLE_ITEM_ERROR_UNSPECIFIED` — не определена; - `OUT_OF_ASSORTMENT` — товар не найден; - `INVALID` — товар не создан; - `INCOMPATIBLE_WAREHOUSE` — неверный идентификатор склада; - `INVALID_BARCODE` — не указан штрихкод; - `MULTIPLICITY` — количество товара не кратно требуемой партии; - `NO_PRICE` — не указана цена; - `BANNED` — товар не доступен к продаже или поставке на выбранный склад; - `ZERO_QUANTITY` — количество товаров в поставке равно 0; - `QUANTITY_GREATER_THEN_MAX` — количество товаров одной SKU больше максимального значения; - `NO_SALES` — у товара нет прод… |
| rejected_items[].rejection_reasons | array<v1BundleItemErrorEnum> |  | Причины отклонения: - `BUNDLE_ITEM_ERROR_UNSPECIFIED` — не определена; - `OUT_OF_ASSORTMENT` — товар не найден; - `INVALID` — товар не создан; - `INCOMPATIBLE_WAREHOUSE` — неверный идентификатор склада; - `INVALID_BARCODE` — не указан штрихкод; - `MULTIPLICITY` — количество товара не кратно требуемой партии; - `NO_PRICE` — не указана цена; - `BANNED` — товар не доступен к продаже или поставке на выбранный склад; - `ZERO_QUANTITY` — количество товаров в поставке равно 0; - `QUANTITY_GREATER_THEN_MAX` — количество товаров одной SKU больше максимального значения; - `NO_SALES` — у товара нет прод… |
| rejected_items[].sku | integer (int64) |  | Идентификатор товара — SKU. |
| rejected_items[].volume | number (double) |  | Объём товара. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
