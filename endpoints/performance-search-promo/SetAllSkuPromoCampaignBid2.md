---
spec: performance
path: /api/client/campaign/all_sku_promo/set_bid
method: GET
operation_id: SetAllSkuPromoCampaignBid2
tags: [Search-Promo]
deprecated: false
---

# GET /api/client/campaign/all_sku_promo/set_bid

**operationId:** `SetAllSkuPromoCampaignBid2`  
**Теги:** Search-Promo  
**Статус:** актуален

**Установить ставку для продвижения в Оплате за заказ — все товары**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| bid | query | string (uint64) |  | Значение ставки в процентах: - `5`, - `7`, - `9`. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Ставка установлена


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
