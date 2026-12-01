---
spec: performance
path: /api/client/campaign/{campaignId}/products/bids/competitive
method: GET
operation_id: GetProductsCompetitiveBids
tags: [Product]
deprecated: false
---

# GET /api/client/campaign/{campaignId}/products/bids/competitive

**operationId:** `GetProductsCompetitiveBids`  
**Теги:** Product  
**Статус:** актуален

**Конкурентные ставки для товара**

Если товар не добавлен в кампанию, в параметре `bid` будет значение `0`. В одном запросе вы можете передать до 200 товаров.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| campaignId | path | string | да | Идентификатор кампании. |
| skus | query | array<string> |  | Список SKU товаров. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Конкурентные ставки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| bids | array<GetProductsCompetitiveBidsResponseBids> |  | Список ставок. |
| bids[].bid | string (uint64) |  | Ставка. |
| bids[].sku | string |  | SKU товара. |
| campaignId | string |  | Идентификатор кампании. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
