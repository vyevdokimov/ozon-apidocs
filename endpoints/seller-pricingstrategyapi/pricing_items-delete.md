---
spec: seller
path: /v1/pricing-strategy/products/delete
method: POST
operation_id: pricing_items-delete
tags: [PricingStrategyAPI]
deprecated: false
---

# POST /v1/pricing-strategy/products/delete

**operationId:** `pricing_items-delete`  
**Теги:** PricingStrategyAPI  
**Статус:** актуален

**Удалить товары из стратегии**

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

### 200 — Ошибки при удалении товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.failed_product_count | integer (int32) |  | Количество товаров с ошибками. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
