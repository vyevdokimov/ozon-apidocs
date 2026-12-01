---
spec: seller
path: /v1/pricing-strategy/status
method: POST
operation_id: pricing_status
tags: [PricingStrategyAPI]
deprecated: false
---

# POST /v1/pricing-strategy/status

**operationId:** `pricing_status`  
**Теги:** PricingStrategyAPI  
**Статус:** актуален

**Изменить статус стратегии**

Можно изменить статус любой стратегии кроме системной.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1UpdateStatusStrategyRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| enabled | boolean |  | Статус стратегии: - `true` — включена, - `false` — отключена. |
| strategy_id | string | да | Идентификатор стратегии. |

## Ответы

### 200 — Статус стратегии изменён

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
