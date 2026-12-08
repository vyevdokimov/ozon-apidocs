---
spec: seller
path: /v1/product/action/timer/update
method: POST
operation_id: ProductAPI_ActionTimerUpdate
tags: [Prices&StocksAPI]
deprecated: false
---

# POST /v1/product/action/timer/update

**operationId:** `ProductAPI_ActionTimerUpdate`  
**Теги:** Prices&StocksAPI  
**Статус:** актуален

**Обновить таймер актуальности ограничений для акций и стратегий**

Минимальная цена действует 30 дней после установки. После этого настройка выключается. Вы можете продлить её: вызовите метод повторно и укажите `product_ids`.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ProductActionTimerUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| product_ids | array<string> |  | Список идентификаторов товаров в системе Ozon — `product_id`. |

## Ответы

### 200 — Обновлено


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
