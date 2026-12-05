---
spec: seller
path: /v1/product/prices/details
method: POST
operation_id: ProductPricesDetails
tags: [Premium]
deprecated: false
---

# POST /v1/product/prices/details

**operationId:** `ProductPricesDetails`  
**Теги:** Premium  
**Статус:** актуален

**Получить подробную информацию о ценах товаров**

Доступно для продавцов с подпиской Premium Pro.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ProductPricesDetailsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<string> | да | Список SKU. |

## Ответы

### 200 — Информация о ценах товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| prices | array<v1ProductPricesDetailsResponsePrice> |  | Цены товаров. |
| prices[].customer_price.amount | string |  | Сумма. |
| prices[].customer_price.currency | string |  | Валюта. |
| prices[].discount_percent | number (float) |  | Процент скидки за счёт Ozon. |
| prices[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| prices[].price.amount | string |  | Сумма. |
| prices[].price.currency | string |  | Валюта. |
| prices[].price_indexes | array<product.v1.ProductPricesDetailsResponse.Price.PriceIndex> |  | Индекс цен товара. |
| prices[].price_indexes | array<product.v1.ProductPricesDetailsResponse.Price.PriceIndex> |  | Индекс цен товара. |
| prices[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| prices[].weight_index | array<product.v1.ProductPricesDetailsResponse.Price.WeightIndex> |  | Средневзвешенный индекс цен. Если `weight_index = null`, индекс получить не удалось. |
| prices[].weight_index | array<product.v1.ProductPricesDetailsResponse.Price.WeightIndex> |  | Средневзвешенный индекс цен. Если `weight_index = null`, индекс получить не удалось. |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
