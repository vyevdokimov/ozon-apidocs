---
spec: seller
path: /v1/assembly/fbs/product/list
method: POST
operation_id: AssemblyFbsProductList
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/assembly/fbs/product/list

**operationId:** `AssemblyFbsProductList`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Получить список товаров в отправлениях**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1AssemblyFbsProductListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.cutoff_from | string (date-time) | да | Фильтр по времени, до которого продавцу нужно собрать заказ. Начало периода. Формат: `YYYY-MM-DDThh:mm:ss.mcsZ`. Пример: `2020-03-18T07:34:50.359Z`. |
| filter.cutoff_to | string (date-time) | да | Фильтр по времени, до которого продавцу нужно собрать заказ. Конец периода. Формат: `YYYY-MM-DDThh:mm:ss.mcsZ`. Пример: `2020-03-18T07:34:50.359Z`. |
| filter.delivery_method_id | integer (int64) |  | Идентификатор способа доставки. Можно получить с помощью метода [/v1/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodList). |
| limit | integer (int64) | да | Количество значений на странице. |
| offset | integer (int64) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, ответ начнётся с 11 найденного элемента. |
| sort_dir | object (v1AssemblyFbsProductListRequestSortDirEnum) |  |  |

## Ответы

### 200 — Список товаров в отправлениях

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | Признак, что в ответе вернули не все товары: - `true` — сделайте повторный запрос с другим значением `offset`, чтобы получить остальные значения; - `false` — ответ содержит все значения. |
| products | array<AssemblyFbsProductListResponseProducts> |  | Список товаров. |
| products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| products[].picture_url | string |  | Ссылка на изображение товара. |
| products[].postings | array<ProductsPostings> |  | Список отправлений. |
| products[].postings | array<ProductsPostings> |  | Список отправлений. |
| products[].product_name | string |  | Название товара. |
| products[].quantity | integer (int32) |  | Количество товара. |
| products[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| products_count | integer (int32) |  | Количество товаров. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
