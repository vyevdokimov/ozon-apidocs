---
spec: seller
path: /v1/product/info/subscription
method: POST
operation_id: ProductAPI_GetProductInfoSubscription
tags: [ProductAPI]
deprecated: false
---

# POST /v1/product/info/subscription

**operationId:** `ProductAPI_GetProductInfoSubscription`  
**Теги:** ProductAPI  
**Статус:** актуален

**Количество подписавшихся на товар пользователей**

Метод для получения количества пользователей, которые нажали **Узнать о поступлении** на странице товара. Вы можете передать несколько товаров в запросе.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1GetProductInfoSubscriptionRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<string> | да | Список SKU, идентификаторов товара в системе Ozon. |

## Ответы

### 200 — Количество подписавшихся пользователей

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<v1GetProductInfoSubscriptionResponseResult> |  | Результат работы метода. |
| result[].count | integer (int64) |  | Количество подписавшихся пользователей. |
| result[].sku | integer (int64) |  | Идентификатор товара в системе Ozon, SKU. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
