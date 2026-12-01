---
spec: performance
path: /api/client/search_promo/product/disable
method: POST
operation_id: ExternalCampaign_BatchDisableProducts
tags: [Search-Promo]
deprecated: false
---

# POST /api/client/search_promo/product/disable

**operationId:** `ExternalCampaign_BatchDisableProducts`  
**Теги:** Search-Promo  
**Статус:** актуален

**Отключить продвижение товара в оплате за заказ**

В одном запросе можно передать максимум 1000 товаров.

## Параметры

Параметров нет.

## Тело запроса

Схема: `extcampaignBatchDisableProductsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<string> |  | Список идентификаторов товаров. |

## Ответы

### 200 — Продвижение товара отключено

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| — | object |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
