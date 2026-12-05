---
spec: seller
path: /v1/pricing-strategy/delete
method: POST
operation_id: pricing_delete
tags: [PricingStrategyAPI]
deprecated: false
---

# POST /v1/pricing-strategy/delete

**operationId:** `pricing_delete`  
**Теги:** PricingStrategyAPI  
**Статус:** актуален

**Удалить стратегию**

Можно удалить любую стратегию кроме системной.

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

### 200 — Стратегия удалена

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
