---
spec: seller
path: /v2/products/stocks
method: POST
operation_id: ProductAPI_ProductsStocksV2
tags: [Prices&StocksAPI]
deprecated: false
---

# POST /v2/products/stocks

**operationId:** `ProductAPI_ProductsStocksV2`  
**Теги:** Prices&StocksAPI  
**Статус:** актуален

**Обновить количество товаров на складах**

Позволяет изменить информацию о количестве товара в наличии. Переданный остаток — количество товара в наличии без учёта зарезервированных товаров. Перед обновлением остатков проверьте количество зарезервированных товаров с помощью метода /v2/product/info/stocks-by-warehouse/fbs или /v1/product/info/warehouse/stocks . За один запрос можно изменить наличие для 100 пар товар-склад. С одного аккаунта продавца можно отправить до 80 запросов в минуту. Обновлять остатки у одной пары товар-склад можно только 1 раз в 30 секунд, иначе в параметре result.errors в ответе будет ошибка TOO_MANY_REQUESTS . …

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `productv2ProductsStocksRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| stocks | array<productv2ProductsStocksRequestStock> | да | Информация о товарах на складах. |
| stocks[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| stocks[].product_id | integer (int64) | да | Идентификатор товара в системе Ozon — `product_id`. |
| stocks[].stock | integer (int64) | да | Количество товара в наличии без учёта зарезервированных товаров. |
| stocks[].warehouse_id | integer (int64) | да | Идентификатор склада, полученный из метода [/v1/warehouse/list](#operation/WarehouseAPI_WarehouseList). |

## Ответы

### 200 — Количество товаров обновлено

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result[].errors | array<productv2ProductsStocksResponseError> |  | Массив ошибок, которые возникли при обработке запроса. |
| result[].errors | array<productv2ProductsStocksResponseError> |  | Массив ошибок, которые возникли при обработке запроса. |
| result[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| result[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| result[].updated | boolean |  | Если запрос выполнен успешно и остатки обновлены — `true`. |
| result[].warehouse_id | integer (int64) |  | Идентификатор склада. |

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
