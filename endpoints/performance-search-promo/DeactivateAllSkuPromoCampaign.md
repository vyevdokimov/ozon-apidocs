---
spec: performance
path: /api/client/campaign/all_sku_promo/deactivate
method: GET
operation_id: DeactivateAllSkuPromoCampaign
tags: [Search-Promo]
deprecated: false
---

# GET /api/client/campaign/all_sku_promo/deactivate

**operationId:** `DeactivateAllSkuPromoCampaign`  
**Теги:** Search-Promo  
**Статус:** актуален

**Выключить продвижение в оплате за заказ — все товары**

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Продвижение выключено


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
