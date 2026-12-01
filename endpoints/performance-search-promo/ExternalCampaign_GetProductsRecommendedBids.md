---
spec: performance
path: /api/client/search_promo/bids/recommendation
method: POST
operation_id: ExternalCampaign_GetProductsRecommendedBids
tags: [Search-Promo]
deprecated: true
---

# POST /api/client/search_promo/bids/recommendation

**operationId:** `ExternalCampaign_GetProductsRecommendedBids`  
**Теги:** Search-Promo  
**Статус:** устарел (deprecated)

**Рекомендованные ставки для товаров**

За один запрос вы можете передать до 200 SKU.

## Параметры

Параметров нет.

## Тело запроса

Схема: `extcampaignGetProductsRecommendedBidsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<string> |  | Список идентификаторов товаров. |

## Ответы

### 200 — Рекомендованные ставки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| recommendedBids | object |  | Список рекомендованных ставок. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
