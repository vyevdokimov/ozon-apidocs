---
spec: seller
path: /v1/product/related-sku/get
method: POST
operation_id: ProductAPI_ProductGetRelatedSKU
tags: [ProductAPI]
deprecated: false
---

# POST /v1/product/related-sku/get

**operationId:** `ProductAPI_ProductGetRelatedSKU`  
**Теги:** ProductAPI  
**Статус:** актуален

**Получить связанные SKU**

Метод для получения единого SKU по старым идентификаторам SKU FBS и SKU FBO. В ответе будут все SKU, связанные с переданными. Метод может обработать любые SKU, даже скрытые или удалённые. Передавайте до 200 SKU в одном запросе.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ProductGetRelatedSKURequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| sku | array<string> | да | Список SKU. |

## Ответы

### 200 — Информация об SKU

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<v1ProductGetRelatedSKUResponseItem> |  | Информация о связанных SKU. |
| errors | array<v1ProductGetRelatedSKUResponseError> |  | Ошибки. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
