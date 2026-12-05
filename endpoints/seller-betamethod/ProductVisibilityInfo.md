---
spec: seller
path: /v1/product/visibility/info
method: POST
operation_id: ProductVisibilityInfo
tags: [BetaMethod]
deprecated: false
---

# POST /v1/product/visibility/info

**operationId:** `ProductVisibilityInfo`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить информацию о видимости товара**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1951-Novyi-metod-upravleniia-vidimostiu-na-vitrinakh/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `product.v1.ProductVisibilityInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<string> |  | Идентификаторы товаров в системе Ozon — SKU. |

## Ответы

### 200 — Информация о видимости товара

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<product.v1.ProductVisibilityInfoResponse.Item> |  | Список товаров. |
| items[].showcases_visibility | object (product.v1.ProductVisibilityInfoResponse.Item.ShowcasesVisibility.Enum) |  |  |
| items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
