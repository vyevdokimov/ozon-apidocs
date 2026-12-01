---
spec: seller
path: /v1/product/info/stocks-by-warehouse/fbo
method: POST
operation_id: GetProductInfoStocksByWarehouseFbo
tags: [Prices&StocksAPI]
deprecated: false
---

# POST /v1/product/info/stocks-by-warehouse/fbo

**operationId:** `GetProductInfoStocksByWarehouseFbo`  
**Теги:** Prices&StocksAPI  
**Статус:** актуален

**Получить информацию об остатках на складах FBO**

Передайте в запросе `offer_ids` или `skus`.

## Параметры

Параметров нет.

## Тело запроса

Схема: `product.v1.GetProductInfoStocksByWarehouseFboRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| limit | integer (uint64) | да | Количество значений в ответе. |
| offer_ids | array<string> |  | Идентификатор товаров в системе продавца — артикул. |
| skus | array<string> |  | Идентификатор товаров в системе Ozon — SKU. |

## Ответы

### 200 — Информация об остатках.

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| has_next | boolean |  | `true`, если в ответе вернулись не все значения. |
| products | array<product.v1.GetProductInfoStocksByWarehouseFboResponse.Product> |  | Остатки товаров FBO. |
| products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| products[].present | integer (int64) |  | Общее количество товара на складе. |
| products[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| products[].reserved | integer (int64) |  | Количество зарезервированных товаров на складе. |
| products[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| products[].warehouse_id | integer (int64) |  | Идентификатор склада. Можно получить с помощью метода [/v1/warehouse/ozon/list](#operation/WarehouseOZONList). |

### default — Ошибка.

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
