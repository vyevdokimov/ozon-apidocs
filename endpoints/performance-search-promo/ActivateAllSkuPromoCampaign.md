---
spec: performance
path: /api/client/campaign/all_sku_promo/activate
method: GET
operation_id: ActivateAllSkuPromoCampaign
tags: [Search-Promo]
deprecated: false
---

# GET /api/client/campaign/all_sku_promo/activate

**operationId:** `ActivateAllSkuPromoCampaign`  
**Теги:** Search-Promo  
**Статус:** актуален

**Включить продвижение в оплате за заказ — все товары**

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Продвижение включено

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| selectedBid | string (uint64) |  | Выбранная ставка для продвижения. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
