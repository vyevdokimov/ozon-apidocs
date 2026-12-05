---
spec: seller
path: /v1/pricing-strategy/product/info
method: POST
operation_id: pricing_items-info
tags: [PricingStrategyAPI]
deprecated: false
---

# POST /v1/pricing-strategy/product/info

**operationId:** `pricing_items-info`  
**Теги:** PricingStrategyAPI  
**Статус:** актуален

**Цена товара у конкурента**

Если вы добавили товар в стратегию ценообразования, метод вернёт цену и ссылку на товар у конкурента.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetStrategyItemInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| product_id | integer (int64) | да | Идентификатор товара в системе Ozon — `product_id`. |

## Ответы

### 200 — Цена товара у конкурента

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.strategy_id | string |  | Идентификатор стратегии. |
| result.is_enabled | boolean |  | `true`, если товар участвует в стратегии ценообразования. |
| result.strategy_product_price | integer (int32) |  | Цена по стратегии. |
| result.price_downloaded_at | string |  | Дата установки цены по стратегии. |
| result.strategy_competitor_id | integer (int64) |  | Идентификатор конкурента. |
| result.strategy_competitor_product_url | string |  | Ссылка на товар конкурента. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
