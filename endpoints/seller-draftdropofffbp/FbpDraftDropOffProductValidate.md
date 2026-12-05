---
spec: seller
path: /v1/fbp/draft/drop-off/product/validate
method: POST
operation_id: FbpDraftDropOffProductValidate
tags: [DraftDropOffFBP]
deprecated: false
---

# POST /v1/fbp/draft/drop-off/product/validate

**operationId:** `FbpDraftDropOffProductValidate`  
**Теги:** DraftDropOffFBP  
**Статус:** актуален

**Проверить список товаров, которые склад партнёра может принять**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpDraftDropOffProductValidateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<v1FbpDraftDropOffProductValidateRequestSkuItem> | да | Идентификаторы товаров в системе Ozon — SKU. |
| skus[].count | integer (int32) | да | Количество. |
| skus[].sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Результат проверки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| approved_items | array<v1FbpDraftDropOffProductValidateResponseApprovedItem> |  | Принятые товары. |
| approved_items[].barcode | string |  | Штрихкод товара. |
| approved_items[].icon_name | string |  | Ссылка на изображение товара. |
| approved_items[].name | string |  | Название товара. |
| approved_items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| approved_items[].quantity | integer (int32) |  | Количество товара. |
| approved_items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| approved_items[].volume | number (double) |  | Объём товара. |
| bundle_generated | boolean |  | `true`, если создан товарный состав. |
| bundle_id | string |  | Идентификатор провалидированного списка товаров. |
| rejected_items | array<v1FbpDraftDropOffProductValidateResponseRejectedItem> |  | Отклонённые товары. |
| rejected_items[].barcode | string |  | Штрихкод товара. |
| rejected_items[].icon_name | string |  | Ссылка на изображение товара. |
| rejected_items[].name | string |  | Название товара. |
| rejected_items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| rejected_items[].quantity | integer (int32) |  | Количество товара. |
| rejected_items[].rejection_reasons | array<v1BundleItemErrorEnum> |  | Причины отказа в приёмке: - `BUNDLE_ITEM_ERROR_UNSPECIFIED` — не определена; - `OUT_OF_ASSORTMENT` — товара нет в ассортименте поставки; - `INVALID` — неверный статус; - `INCOMPATIBLE_WAREHOUSE` — неверный идентификатор склада; - `INVALID_BARCODE` — штрихкод не указан; - `MULTIPLICITY` — количество товара не кратно упаковке; - `NO_PRICE` — цена не указана; - `BANNED` — товар заблокирован; - `ZERO_QUANTITY` — количество товара не может быть 0; - `QUANTITY_GREATER_THEN_MAX` — превышено максимальное количество товара для одного SKU; - `NO_SALES` — у товара нет продаж больше 60 дней; - `SURPLUS` … |
| rejected_items[].rejection_reasons | array<v1BundleItemErrorEnum> |  | Причины отказа в приёмке: - `BUNDLE_ITEM_ERROR_UNSPECIFIED` — не определена; - `OUT_OF_ASSORTMENT` — товара нет в ассортименте поставки; - `INVALID` — неверный статус; - `INCOMPATIBLE_WAREHOUSE` — неверный идентификатор склада; - `INVALID_BARCODE` — штрихкод не указан; - `MULTIPLICITY` — количество товара не кратно упаковке; - `NO_PRICE` — цена не указана; - `BANNED` — товар заблокирован; - `ZERO_QUANTITY` — количество товара не может быть 0; - `QUANTITY_GREATER_THEN_MAX` — превышено максимальное количество товара для одного SKU; - `NO_SALES` — у товара нет продаж больше 60 дней; - `SURPLUS` … |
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
