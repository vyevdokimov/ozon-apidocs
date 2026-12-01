---
spec: seller
path: /v1/product/info/warehouse/stocks
method: POST
operation_id: ProductInfoWarehouseStocks
tags: [Prices&StocksAPI]
deprecated: false
---

# POST /v1/product/info/warehouse/stocks

**operationId:** `ProductInfoWarehouseStocks`  
**Теги:** Prices&StocksAPI  
**Статус:** актуален

**Получить информацию по остаткам на складе FBS и rFBS**

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1ProductInfoWarehouseStocksRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| limit | integer (int64) | да | Количество значений на странице. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Количество товара на складе FBS и rFBS

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. Если параметр пустой, данных больше нет. |
| has_next | boolean |  | Признак, что в ответе вернули не все товары: - `true` — сделайте повторный запрос с другим значением `cursor`, чтобы получить остальные значения; - `false` — ответ содержит все значения. |
| stocks | array<ProductInfoWarehouseStocksResponseStocks> |  | Информация об остатках товара. |
| stocks[].free_stock | integer (int64) |  | Количество товара на складе, которое доступно для заказа. |
| stocks[].offer_id | string |  | Идентификатор товара в системе продавца — `offer_id`. |
| stocks[].present | integer (int64) |  | Общее количество товара на складе. |
| stocks[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| stocks[].reserved | integer (int64) |  | Количество зарезервированных товаров на складе. |
| stocks[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| stocks[].updated_at | string (date-time) |  | Дата последнего обновления товара. |
| stocks[].warehouse_id | integer (int64) |  | Идентификатор склада. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
