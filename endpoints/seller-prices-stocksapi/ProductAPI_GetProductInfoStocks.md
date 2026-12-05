---
spec: seller
path: /v4/product/info/stocks
method: POST
operation_id: ProductAPI_GetProductInfoStocks
tags: [Prices&StocksAPI]
deprecated: false
---

# POST /v4/product/info/stocks

**operationId:** `ProductAPI_GetProductInfoStocks`  
**Теги:** Prices&StocksAPI  
**Статус:** актуален

**Информация о количестве товаров**

7 декабря 2026 года отключим параметр total в ответе метода. Переключитесь на total_items . Возвращает информацию о ĸоличестве товаров по схемам FBO, FBS, rFBS и FBP: - сĸольĸо единиц есть в наличии, - сĸольĸо зарезервировано поĸупателями. Чтобы получить аналитику по остаткам по схеме FBO, используйте метод [/v1/analytics/stocks](#operation/AnalyticsAPI_AnalyticsStocks).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v4GetProductInfoStocksRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.offer_id | array<string> |  | Фильтр по параметру `offer_id`. Можно передавать список значений. |
| filter.product_id | array<string> |  | Фильтр по параметру `product_id`. Можно передавать список значений. |
| filter.visibility | object (v4Visibility) |  |  |
| filter.with_quant.created | boolean |  | Активные эконом-товары. |
| filter.with_quant.exists | boolean |  | Эконом-товары во всех статусах. |
| limit | integer (int32) | да | Количество значений на странице. Минимум — 1, максимум — 1000. |

## Ответы

### 200 — Количество товара

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| items | array<v4GetProductInfoStocksResponseItem> |  | Информация о товарах. |
| items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| items[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| items[].stocks | array<GetProductInfoStocksResponseStock> |  | Информация об остатках. |
| items[].stocks | array<GetProductInfoStocksResponseStock> |  | Информация об остатках. |
| total | integer (int32) |  | Количество уникальных товаров, для которых выводится информация об остатках. |
| total_items | integer (int64) |  | Количество уникальных товаров, для которых выводится информация об остатках. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
