---
spec: performance
path: /api/client/search_promo/get_cpo_min_bids
method: POST
operation_id: ExternalCampaign_GetCPOMinBids
tags: [Search-Promo]
deprecated: false
---

# POST /api/client/search_promo/get_cpo_min_bids

**operationId:** `ExternalCampaign_GetCPOMinBids`  
**Теги:** Search-Promo  
**Статус:** актуален

**Получить фиксированные ставки для товаров**

За один запрос вы можете передать до 200 SKU.

## Параметры

Параметров нет.

## Тело запроса

Схема: `extcampaignGetProductsRecommendedBidsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<string> |  | Список идентификаторов товаров. |

## Ответы

### 200 — Фиксированные ставки получены

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| bids | array<extcampaignGetCPOMinBidsResponseItem> |  | Информация о ставках. |
| bids[].bid | number (double) |  | Значение ставки. |
| bids[].sku | string (uint64) |  | SKU продвигаемого товара. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
