---
spec: performance
path: /api/client/campaign/{campaignId}/objects
method: GET
operation_id: ListCampaignObjects
tags: [Campaign]
deprecated: false
---

# GET /api/client/campaign/{campaignId}/objects

**operationId:** `ListCampaignObjects`  
**Теги:** Campaign  
**Статус:** актуален

**Список продвигаемых объектов в кампании**

Метод для получения списка продвигаемых объектов в кампаниях «Оплата за клик», «Баннеры» и «Видеобаннеры». Чтобы получить товары в кампании «Оплата за заказ», используйте [POST /campaign/search_promo/v2/products](#operation/ExternalCampaign_ListSearchPromoProductsV2).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| campaignId | path | string (uint64) | да | Идентификатор кампании. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Список рекламируемых объектов в кампании

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| list | array<extcampaignCampaignObject> |  | Список идентификаторов рекламируемых объектов. |
| list[].id | string (uint64) |  | Идентификатор рекламируемого объекта: - SKU — для рекламы товаров в спонсорских полках и в каталоге; - числовой идентификатор — для баннерных кампаний. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
