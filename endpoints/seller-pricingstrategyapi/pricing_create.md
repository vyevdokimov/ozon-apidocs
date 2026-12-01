---
spec: seller
path: /v1/pricing-strategy/create
method: POST
operation_id: pricing_create
tags: [PricingStrategyAPI]
deprecated: false
---

# POST /v1/pricing-strategy/create

**operationId:** `pricing_create`  
**Теги:** PricingStrategyAPI  
**Статус:** актуален

**Создать стратегию**

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1CreatePricingStrategyRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| competitors | array<v1Competitor> | да | Список конкурентов. |
| competitors[].coefficient | number (float) | да | Коэффициент, на который будет умножаться минимальная цена среди конкурентов. Допустимый диапазон — от `0.5` до `1.2`. |
| competitors[].competitor_id | integer (int64) | да | Идентификатор конкурента. |
| strategy_name | string | да | Название стратегии. |

## Ответы

### 200 — Стратегия создана

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.strategy_id | string |  | Идентификатор стратегии. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
