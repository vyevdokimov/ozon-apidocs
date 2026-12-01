---
spec: seller
path: /v1/actions/products/deactivate
method: POST
operation_id: PromosProductsDeactivate
tags: [Promos]
deprecated: true
---

# POST /v1/actions/products/deactivate

**operationId:** `PromosProductsDeactivate`  
**Теги:** Promos  
**Статус:** устарел (deprecated)

**Удалить товары из акции**

13 октября 2026 года отключим метод. Переключитесь на /v2/actions/products/deactivate . Метод для удаления товаров из акции.

## Параметры

Параметров нет.

## Тело запроса

Схема: `seller_apiProductIDsV1Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | number (double) | да | Идентификатор акции. Можно получить с помощью метода [/v1/actions](#operation/Promos). |
| product_ids | array<number> | да | Список идентификаторов товаров в системе Ozon — `product_id`. |

## Ответы

### 200 — Товары удалены из акции

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.product_ids | array<number> |  | Список идентификаторов товаров, которые удалены из акции. |
| result.rejected | array<seller_apiProductV1ResponseProductDeactivate> |  | Список товаров, которые не удалось удалить из акции. |
| result.rejected[].product_id | number (double) |  | Идентификатор товара в системе Ozon — `product_id`. |
| result.rejected[].reason | string |  | Причина, почему товар не удалён из акции. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
