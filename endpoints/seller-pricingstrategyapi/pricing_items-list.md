---
spec: seller
path: /v1/pricing-strategy/products/list
method: POST
operation_id: pricing_items-list
tags: [PricingStrategyAPI]
deprecated: false
---

# POST /v1/pricing-strategy/products/list

**operationId:** `pricing_items-list`  
**Теги:** PricingStrategyAPI  
**Статус:** актуален

**Список товаров в стратегии**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1StrategyRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| strategy_id | string | да | Идентификатор стратегии. |

## Ответы

### 200 — Список товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.product_id | array<string> |  | Идентификатор товара в системе Ozon — `product_id`. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
