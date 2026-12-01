---
spec: performance
path: /api/client/products_with_bonuses
method: GET
operation_id: ExternalCampaign_ListProductsWithBonuses2
tags: [Campaign]
deprecated: false
---

# GET /api/client/products_with_bonuses

**operationId:** `ExternalCampaign_ListProductsWithBonuses2`  
**Теги:** Campaign  
**Статус:** актуален

**Список товаров с бонусами**

Возвращает список SKU товаров, на которые начислены бонусы. За клик на товар в первую очередь тратятся начисленные на него бонусы. Если бонусы кончились, тратится общий бюджет кампании.

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Список товаров с бонусами

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<string> |  | Список SKU товаров. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
