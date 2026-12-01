---
spec: seller
path: /v1/pricing-strategy/list
method: POST
operation_id: pricing_list
tags: [PricingStrategyAPI]
deprecated: false
---

# POST /v1/pricing-strategy/list

**operationId:** `pricing_list`  
**Теги:** PricingStrategyAPI  
**Статус:** актуален

**Список стратегий**

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1GetStrategyListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| page | integer (int64) | да | Страница списка, с которой нужно выгрузить стратегии. Минимальное значение — `1`. |
| limit | integer (int64) | да | Максимальное количество стратегий на странице. Допустимые значения — от `1` до `50`. |

## Ответы

### 200 — Список стратегий

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| strategies | array<GetStrategyListResponseStrategy> |  | Список стратегий. |
| strategies[].id | string |  | Идентификатор стратегии. |
| strategies[].name | string |  | Название стратегии. |
| strategies[].type | string |  | Тип стратегии: - `MIN_EXT_PRICE` — системная, - `COMP_PRICE` — пользовательская. |
| strategies[].update_type | string |  | Тип последнего изменения стратегии: - `strategyEnabled` — возобновлена, - `strategyDisabled` — остановлена, - `strategyChanged` — обновлена, - `strategyCreated` — создана, - `strategyItemsListChanged` — изменён набор товаров в стратегии. |
| strategies[].updated_at | string |  | Дата последнего изменения. |
| strategies[].products_count | integer (int64) |  | Количество товаров в стратегии. |
| strategies[].competitors_count | integer (int64) |  | Количество выбранных конкурентов. |
| strategies[].enabled | boolean |  | Статус стратегии: - `true` — включена, - `false` — отключена. |
| total | integer (int32) |  | Общее количество стратегий. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
