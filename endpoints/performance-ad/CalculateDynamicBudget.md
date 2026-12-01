---
spec: performance
path: /external/api/dynamic_budget
method: POST
operation_id: CalculateDynamicBudget
tags: [Ad]
deprecated: true
---

# POST /external/api/dynamic_budget

**operationId:** `CalculateDynamicBudget`  
**Теги:** Ad  
**Статус:** устарел (deprecated)

**Рассчитать минимальный бюджет кампании**

1 сентября 2025 года метод будет отключён. Теперь минимальный бюджет рассчитывается по формуле: 2&nbsp;000 рублей × 1 SKU .

## Параметры

Параметров нет.

## Тело запроса

Схема: `extcampaignCalculateDynamicBudgetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| createCampaign.autopilotStrategy | object (camptypeDBproductAutopilotStrategy) |  |  |
| createCampaign.placement | object (advcamptypePlacement) |  |  |
| createCampaign.skusCount | string (uint64) |  | Количество товаров. |
| updateCampaign.addingSkus | array<string> |  | Товары, которые добавили в кампанию. |
| updateCampaign.autopilotStrategy.strategy | object (camptypeDBproductAutopilotStrategy) |  |  |
| updateCampaign.campaignId | string (uint64) |  | Идентификатор кампании. |

## Ответы

### 200 — Результат запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| campaignBudget | string (uint64) |  | Бюджет рекламной кампании. Единица измерения — одна миллионная доля рубля, округляется до копеек. Например, значение `1 000 000` в параметре равно 1 рублю. |
| dynamicBudget | string (uint64) |  | Минимальный бюджет. |
| dynamicBudgetType | object (camptypeDynamicBudgetType) |  |  |
| skuPrice | string (uint64) |  | Сумма в рублях, на которую увеличивается минимальный бюджет за каждый добавленный в кампанию товар. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
