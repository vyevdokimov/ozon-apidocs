---
spec: performance
path: /api/client/search_promo/product/enable
method: POST
operation_id: ExternalCampaign_BatchEnableProducts
tags: [Search-Promo]
deprecated: false
---

# POST /api/client/search_promo/product/enable

**operationId:** `ExternalCampaign_BatchEnableProducts`  
**Теги:** Search-Promo  
**Статус:** актуален

**Включить продвижение товара в оплате за заказ**

В одном запросе можно передать максимум 1000 товаров.

## Параметры

Параметров нет.

## Тело запроса

Схема: `extcampaignBatchEnableProductsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<string> |  | Список идентификаторов товаров. |

## Ответы

### 200 — Продвижение товара включено

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| response | array<extcampaignBatchEnableProductsResponseResponseCellextcampaignBatchEnableProductsResponseResponseCell> |  | Ответ метода. |
| response[].bid | number (double) |  | Значения ставок. |
| response[].error | string |  | Ошибка, из-за которой нельзя включить продвижение товара. |
| response[].sku | string (uint64) |  | SKU продвигаемого товара. |
| response[].update | boolean |  | `true`, если продвижение товара включилось. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
