---
spec: seller
path: /v2/product/info/stocks-by-warehouse/fbs
method: POST
operation_id: ProductAPI_GetProductInfoStocksByWarehouseFbsV2
tags: [Prices&StocksAPI]
deprecated: false
---

# POST /v2/product/info/stocks-by-warehouse/fbs

**operationId:** `ProductAPI_GetProductInfoStocksByWarehouseFbsV2`  
**Теги:** Prices&StocksAPI  
**Статус:** актуален

**Получить информацию об остатках на складах продавца**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2GetProductInfoStocksByWarehouseFbsRequestV2`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| limit | integer (uint64) | да | Количество значений в ответе. |
| offer_id | array<string> |  | Идентификаторы товаров в системе продавца — артикул. |
| sku | array<string> |  | Идентификаторы товаров в системе Ozon — SKU. |

## Ответы

### 200 — Количество товаров на складах

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| has_next | boolean |  | `true`, если в ответе вернули не все товары. |
| products | array<v2GetProductInfoStocksByWarehouseFbsResponseV2Product> |  | Остатки товаров. |
| products[].free_stock | integer (int64) |  | Количество доступных для продажи товаров. |
| products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| products[].present | integer (int64) |  | Общее количество товара на складе. |
| products[].product_id | integer (int64) |  | Идентификатор товара в системе продавца — артикул. |
| products[].reserved | integer (int64) |  | Количество зарезервированных товаров на складе. |
| products[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| products[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| products[].warehouse_name | string |  | Название склада. |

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
