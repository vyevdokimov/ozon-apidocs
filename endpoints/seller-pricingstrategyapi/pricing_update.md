---
spec: seller
path: /v1/pricing-strategy/update
method: POST
operation_id: pricing_update
tags: [PricingStrategyAPI]
deprecated: false
---

# POST /v1/pricing-strategy/update

**operationId:** `pricing_update`  
**Теги:** PricingStrategyAPI  
**Статус:** актуален

**Обновить стратегию**

Можно обновить все стратегии кроме системной.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1UpdatePricingStrategyRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| competitors | array<v1Competitor> | да | Список конкурентов. |
| competitors[].coefficient | number (float) | да | Коэффициент, на который будет умножаться минимальная цена среди конкурентов. Допустимый диапазон — от `0.5` до `1.2`. |
| competitors[].competitor_id | integer (int64) | да | Идентификатор конкурента. |
| strategy_id | string | да | Идентификатор стратегии. |
| strategy_name | string | да | Название стратегии. |

## Ответы

### 200 — Стратегия обновлена

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| — | object |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
