---
spec: seller
path: /v1/pricing-strategy/strategy-ids-by-product-ids
method: POST
operation_id: pricing_ids
tags: [PricingStrategyAPI]
deprecated: false
---

# POST /v1/pricing-strategy/strategy-ids-by-product-ids

**operationId:** `pricing_ids`  
**Теги:** PricingStrategyAPI  
**Статус:** актуален

**Список идентификаторов стратегий**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ItemIDsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| product_id | array<string> | да | Список идентификаторов товаров в системе Ozon — `product_id`. Максимальное количество — 50. |

## Ответы

### 200 — Список идентификаторов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.products_info | array<GetStrategyIDsByItemIDsResponseProductInfo> |  | Информация о товаре. |
| result.products_info[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| result.products_info[].strategy_id | string |  | Идентификатор стратегии, в которую добавлен товар. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
