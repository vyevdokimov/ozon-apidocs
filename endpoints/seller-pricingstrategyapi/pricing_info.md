---
spec: seller
path: /v1/pricing-strategy/info
method: POST
operation_id: pricing_info
tags: [PricingStrategyAPI]
deprecated: false
---

# POST /v1/pricing-strategy/info

**operationId:** `pricing_info`  
**Теги:** PricingStrategyAPI  
**Статус:** актуален

**Информация о стратегии**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1StrategyRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| strategy_id | string | да | Идентификатор стратегии. |

## Ответы

### 200 — Информация о стратегии

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.competitors | array<v1Competitor> |  | Список конкурентов. |
| result.competitors[].coefficient | number (float) | да | Коэффициент, на который будет умножаться минимальная цена среди конкурентов. Допустимый диапазон — от `0.5` до `1.2`. |
| result.competitors[].competitor_id | integer (int64) | да | Идентификатор конкурента. |
| result.enabled | boolean |  | Статус стратегии: - `true` — включена, - `false` — отключена. |
| result.name | string |  | Название стратегии. |
| result.type | string |  | Тип стратегии: - `MIN_EXT_PRICE` — системная стратегия, - `COMP_PRICE` — пользовательская стратегия. |
| result.update_type | string |  | Тип последнего изменения стратегии: - `strategyEnabled` — возобновлена, - `strategyDisabled` — остановлена, - `strategyChanged` — обновлена, - `strategyCreated` — создана, - `strategyItemsListChanged` — изменён набор товаров в стратегии. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
