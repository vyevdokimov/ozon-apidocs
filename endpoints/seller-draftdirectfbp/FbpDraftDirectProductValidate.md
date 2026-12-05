---
spec: seller
path: /v1/fbp/draft/direct/product/validate
method: POST
operation_id: FbpDraftDirectProductValidate
tags: [DraftDirectFBP]
deprecated: false
---

# POST /v1/fbp/draft/direct/product/validate

**operationId:** `FbpDraftDirectProductValidate`  
**Теги:** DraftDirectFBP  
**Статус:** актуален

**Проверить список товаров для склада партнёра**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpDraftDirectProductValidateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<v1FbpDraftDirectProductValidateRequestSkuItem> | да | Идентификаторы товаров в системе Ozon — SKU. |
| skus[].count | integer (int64) | да | Количество единиц товара в поставке. |
| skus[].sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Результат проверки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| approved_items | array<v1FbpDraftDirectProductValidateResponseApprovedItem> |  | Подтверждённые товары. |
| approved_items[].barcode | string |  | Штрихкод. |
| approved_items[].icon_name | string |  | Ссылка на изображение товара. |
| approved_items[].name | string |  | Наименование товара. |
| approved_items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| approved_items[].quantity | integer (int32) |  | Количество товара. |
| approved_items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| approved_items[].volume | number (double) |  | Объём товара. |
| bundle_generated | boolean |  | `true`, если провалидированный список товаров создан. |
| bundle_id | string |  | Идентификатор провалидированного списка товаров. |
| rejected_items | array<v1FbpDraftDirectProductValidateResponseRejectedItem> |  | Отклонённые товары. |
| rejected_items[].barcode | string |  | Штрихкод. |
| rejected_items[].icon_name | string |  | Ссылка на изображение товара. |
| rejected_items[].name | string |  | Наименование товара. |
| rejected_items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| rejected_items[].quantity | integer (int32) |  | Количество товара. |
| rejected_items[].rejection_reasons | array<v1BundleItemErrorEnum> |  | Причины отклонения: - `BUNDLE_ITEM_ERROR_UNSPECIFIED` — не определена; - `OUT_OF_ASSORTMENT` — товар не найден; - `INVALID` — товар не создан; - `INCOMPATIBLE_WAREHOUSE` — неверный идентификатор склада; - `INVALID_BARCODE` — не указан штрихкод; - `MULTIPLICITY` — количество товара не кратно требуемой партии; - `NO_PRICE` — не указана цена; - `BANNED` — товар не доступен к продаже или поставке на выбранный склад; - `ZERO_QUANTITY` — количество товаров в поставке равно 0; - `QUANTITY_GREATER_THEN_MAX` — количество товаров одной SKU больше максимального значения; - `NO_SALES` — у товара нет прод… |
| rejected_items[].rejection_reasons | array<v1BundleItemErrorEnum> |  | Причины отклонения: - `BUNDLE_ITEM_ERROR_UNSPECIFIED` — не определена; - `OUT_OF_ASSORTMENT` — товар не найден; - `INVALID` — товар не создан; - `INCOMPATIBLE_WAREHOUSE` — неверный идентификатор склада; - `INVALID_BARCODE` — не указан штрихкод; - `MULTIPLICITY` — количество товара не кратно требуемой партии; - `NO_PRICE` — не указана цена; - `BANNED` — товар не доступен к продаже или поставке на выбранный склад; - `ZERO_QUANTITY` — количество товаров в поставке равно 0; - `QUANTITY_GREATER_THEN_MAX` — количество товаров одной SKU больше максимального значения; - `NO_SALES` — у товара нет прод… |
| rejected_items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| rejected_items[].volume | number (double) |  | Объём товара. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
