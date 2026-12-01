---
spec: performance
path: /api/client/campaign/search_promo/carrots/disable
method: POST
operation_id: ExternalCampaign_BatchDisableCarrots4
tags: [Search-Promo]
deprecated: false
---

# POST /api/client/campaign/search_promo/carrots/disable

**operationId:** `ExternalCampaign_BatchDisableCarrots4`  
**Теги:** Search-Promo  
**Статус:** актуален

**Отключить продвижение товаров в акции «Морковск»**

Удаляет товары из акции «Морковск». [Подробнее об акции](https://seller-edu.ozon.ru/how-to-sell-effectively/advertising-of-goods/morkovsk)

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Продвижение отключено

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skuToInfo | object |  | Информация об отключении продвижения по SKU товара. |

### default — An unexpected error response.

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
