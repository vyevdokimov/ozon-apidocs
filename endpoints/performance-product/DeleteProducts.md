---
spec: performance
path: /api/client/campaign/{campaignId}/products/delete
method: POST
operation_id: DeleteProducts
tags: [Product]
deprecated: false
---

# POST /api/client/campaign/{campaignId}/products/delete

**operationId:** `DeleteProducts`  
**Теги:** Product  
**Статус:** актуален

**Удалить товары из кампании**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| campaignId | path | string (uint64) | да | Идентификатор кампании. |

## Тело запроса

Схема: `extcampaignDeleteProductsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| sku | array<string> |  | SKU продвигаемого товара. |

## Ответы

### 200 — Товар удалён из кампании


### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
