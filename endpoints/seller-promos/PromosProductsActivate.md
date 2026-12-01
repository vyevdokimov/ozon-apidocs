---
spec: seller
path: /v1/actions/products/activate
method: POST
operation_id: PromosProductsActivate
tags: [Promos]
deprecated: true
---

# POST /v1/actions/products/activate

**operationId:** `PromosProductsActivate`  
**Теги:** Promos  
**Статус:** устарел (deprecated)

**Добавить товар в акцию**

13 октября 2026 года отключим метод. Переключитесь на /v1/actions/products/update . Метод для добавления товаров в доступную акцию.

## Параметры

Параметров нет.

## Тело запроса

Схема: `seller_apiActivateProductV1Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | number (double) | да | Идентификатор акции. Можно получить с помощью метода [/v1/actions](#operation/Promos). |
| products | array<seller_apiProductPrice> | да | Список товаров. |
| products[].product_id | number (double) | да | Идентификатор товара в системе Ozon — `product_id`. |
| products[].action_price | number (double) | да | Цена товара по акции. |
| products[].stock | number (double) |  | Количество единиц товара в акции типа «Скидка на сток». |

## Ответы

### 200 — Товар добавлен в акцию

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.product_ids | array<number> |  | Список идентификаторов товаров, которые добавлены в акцию. |
| result.rejected | array<seller_apiProductV1ResponseProduct> |  | Список товаров, которые не удалось добавить в акцию. |
| result.rejected[].product_id | number (double) |  | Идентификатор товара в системе Ozon — `product_id`. |
| result.rejected[].reason | string |  | Причина, почему товар не добавлен в акцию. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
