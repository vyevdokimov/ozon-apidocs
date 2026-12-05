---
spec: seller
path: /v1/product/action/timer/status
method: POST
operation_id: ProductAPI_ActionTimerStatus
tags: [Prices&StocksAPI]
deprecated: false
---

# POST /v1/product/action/timer/status

**operationId:** `ProductAPI_ActionTimerStatus`  
**Теги:** Prices&StocksAPI  
**Статус:** актуален

**Получить статус установленного таймера**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ProductActionTimerStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| product_ids | array<string> |  | Список идентификаторов товаров в системе Ozon — `product_id`. |

## Ответы

### 200 — Статусы

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| statuses | array<v1ProductActionTimerStatusResponseStatuses> |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
