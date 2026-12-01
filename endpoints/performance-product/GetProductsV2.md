---
spec: performance
path: /api/client/campaign/{campaignId}/v2/products
method: GET
operation_id: GetProductsV2
tags: [Product]
deprecated: false
---

# GET /api/client/campaign/{campaignId}/v2/products

**operationId:** `GetProductsV2`  
**Теги:** Product  
**Статус:** актуален

**Список товаров кампании**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| campaignId | path | string (uint64) | да | Идентификатор кампании. |
| page | query | integer (int64) |  | Номер страницы. |
| pageSize | query | integer (int64) |  | Размер страницы. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Список товаров кампании

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| products | array<extcampaignGetProductsResponseV2Product> |  | Список товаров кампании. |
| products[].sku | string (uint64) |  | Идентификатор товара: Ozon ID или SKU. |
| products[].bid | string (uint64) |  | Только для стратегии «Средняя стоимость клика». Ставка за один клик — CPC. |
| products[].targetCir | number (double) |  | Только для стратегии «Целевой расход». Целевая доля рекламных расходов в процентах. |
| products[].title | string |  | Название товара. |
| products[].topPosition | string (uint64) |  | Только для стратегии «Вывод в топ». Диапазон позиций в поиске: - `Топ-4`, - `Топ-12`, - `Топ-20`, - `Топ-30`. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
