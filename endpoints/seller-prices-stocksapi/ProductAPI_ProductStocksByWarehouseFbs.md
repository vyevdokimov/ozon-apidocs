---
spec: seller
path: /v1/product/info/stocks-by-warehouse/fbs
method: POST
operation_id: ProductAPI_ProductStocksByWarehouseFbs
tags: [Prices&StocksAPI]
deprecated: false
---

# POST /v1/product/info/stocks-by-warehouse/fbs

**operationId:** `ProductAPI_ProductStocksByWarehouseFbs`  
**Теги:** Prices&StocksAPI  
**Статус:** актуален

**Информация об остатках на складах продавца (FBS и rFBS)**

Метод устаревает и будет отключён 7 апреля 2026 года. Переключитесь на /v2/product/info/stocks-by-warehouse/fbs . Передайте в запросе `offer_id` или `sku`. Если укажете оба, будет использован только `sku`.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `productsv1GetProductInfoStocksByWarehouseFbsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| sku | array<string> |  | Идентификатор товара в системе Ozon — SKU. |
| offer_id | array<string> |  | Идентификатор товара в системе продавца — артикул. |

## Ответы

### 200 — Количество товаров на складах FBS и rFBS

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<productsv1GetProductInfoStocksByWarehouseFbsResponseResult> |  | Результат работы метода. |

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
