---
spec: performance
path: /api/client/campaign/search_promo/carrots/enable
method: POST
operation_id: ExternalCampaign_BatchEnableCarrots4
tags: [Search-Promo]
deprecated: false
---

# POST /api/client/campaign/search_promo/carrots/enable

**operationId:** `ExternalCampaign_BatchEnableCarrots4`  
**Теги:** Search-Promo  
**Статус:** актуален

**Включить продвижение товаров в акции «Морковск»**

Добавляет товары в акцию «Морковск». [Подробнее об акции](https://seller-edu.ozon.ru/how-to-sell-effectively/advertising-of-goods/morkovsk)

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Продвижение включено

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skuToInfo | object |  | Информация о включении продвижения по SKU товара. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
