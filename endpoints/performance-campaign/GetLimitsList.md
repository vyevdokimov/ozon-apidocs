---
spec: performance
path: /api/client/limits/list
method: GET
operation_id: GetLimitsList
tags: [Campaign]
deprecated: false
---

# GET /api/client/limits/list

**operationId:** `GetLimitsList`  
**Теги:** Campaign  
**Статус:** актуален

**Лимиты ставок для инструментов продвижения**

Вы можете получить лимиты ставок по инструментам: - Оплата за заказ: - Минимальная и максимальная ставка для инструмента. - Минимальные ставки за заказ для некоторых категорий товаров. - Спецразмещение и Оплата за клик: - Минимальная и максимальная ставка за клик. - Минимальные ставки за клик для некоторых категорий товаров.

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Лимиты ставок

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| limits | array<extcampaignLimitsData> |  | Минимальные и максимальные ставки для инструментов продвижения. |
| limits[].categories | array<extcampaignCategoriesLimits> |  | Минимальная ставка для категории второго уровня. Если категории нет в списке, применяется минимальная ставка для инструмента. |
| limits[].categories | array<extcampaignCategoriesLimits> |  | Минимальная ставка для категории второго уровня. Если категории нет в списке, применяется минимальная ставка для инструмента. |
| limits[].maxBid | number (double) |  | Максимальная ставка в рублях. |
| limits[].minBid | number (double) |  | Минимальная ставка в рублях. |
| limits[].objectType | string |  | Тип инструмента: - `SKU` — Оплата за клик, - `SEARCH_PROMO` — Оплата за заказ. |
| limits[].paymentMethod | string |  | Способ оплаты: - `CPO` — оплата за заказ, - `CPC` — оплата за клик, - `CPM` — оплата за 1000 показов. |
| limits[].placement | string |  | Тип кампании: - `CAMPAIGN_PLACEMENT_SEARCH_AND_CATEGORY` — Поиск и рекомендации; - `CAMPAIGN_PLACEMENT_TOP_PROMOTION` — Поиск; - `CAMPAIGN_PLACEMENT_OVERTOP` — Спецразмещение. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
