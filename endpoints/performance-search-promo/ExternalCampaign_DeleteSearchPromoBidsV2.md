---
spec: performance
path: /api/client/campaign/search_promo/v2/bids/delete
method: POST
operation_id: ExternalCampaign_DeleteSearchPromoBidsV2
tags: [Search-Promo]
deprecated: false
---

# POST /api/client/campaign/search_promo/v2/bids/delete

**operationId:** `ExternalCampaign_DeleteSearchPromoBidsV2`  
**Теги:** Search-Promo  
**Статус:** актуален

**Удалить товар из продвижения в оплате за заказ**

В одном запросе можно передать максимум 1000 товаров.

## Параметры

Параметров нет.

## Тело запроса

Схема: `extcampaignDeleteSearchPromoBidsRequestV2`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| sku | array<string> |  | Список идентификаторов товаров. |

## Ответы

### 200 — Товар удалён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| — | object |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
