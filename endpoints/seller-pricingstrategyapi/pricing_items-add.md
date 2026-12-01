---
spec: seller
path: /v1/pricing-strategy/products/add
method: POST
operation_id: pricing_items-add
tags: [PricingStrategyAPI]
deprecated: false
---

# POST /v1/pricing-strategy/products/add

**operationId:** `pricing_items-add`  
**Теги:** PricingStrategyAPI  
**Статус:** актуален

**Добавить товары в стратегию**

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1AddStrategyItemsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| product_id | array<string> | да | Список идентификаторов товаров в системе Ozon — `product_id`. Максимальное количество — 50. |
| strategy_id | string | да | Идентификатор стратегии. |

## Ответы

### 200 — Ошибки при добавлении товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.errors | array<AddStrategyItemsResponseError> |  | Товары с ошибками. |
| result.errors[].code | string |  | Код ошибки. |
| result.errors[].error | string |  | Текст ошибки. |
| result.errors[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| result.failed_product_count | integer (int32) |  | Количество товаров с ошибками. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
