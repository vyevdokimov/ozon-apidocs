---
spec: seller
path: /v1/pricing-strategy/competitors/list
method: POST
operation_id: pricing_competitors
tags: [PricingStrategyAPI]
deprecated: false
---

# POST /v1/pricing-strategy/competitors/list

**operationId:** `pricing_competitors`  
**Теги:** PricingStrategyAPI  
**Статус:** актуален

**Список конкурентов**

Метод для получения списка конкурентов — продавцов с похожими товарами в других интернет-магазинах и маркетплейсах.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1GetCompetitorsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| page | integer (int64) | да | Страница списка, с которой нужно выгрузить конкурентов. Минимальное значение — `1`. |
| limit | integer (int64) | да | Максимальное количество конкурентов на странице. Допустимы значения от `1` до `50`. |

## Ответы

### 200 — Список конкурентов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| competitor | array<GetCompetitorsResponseCompetitorInfo> |  | Список конкурентов. |
| competitor[].name | string |  | Название конкурента. |
| competitor[].id | integer (int64) |  | Идентификатор конкурента. |
| total | integer (int32) |  | Общее количество конкурентов. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
