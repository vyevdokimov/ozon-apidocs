---
spec: performance
path: /api/client/campaign/search_promo/v2/products
method: POST
operation_id: ExternalCampaign_ListSearchPromoProductsV2
tags: [Search-Promo]
deprecated: false
---

# POST /api/client/campaign/search_promo/v2/products

**operationId:** `ExternalCampaign_ListSearchPromoProductsV2`  
**Теги:** Search-Promo  
**Статус:** актуален

**Список товаров в продвижении в оплате за заказ**

## Параметры

Параметров нет.

## Тело запроса

Схема: `extcampaignListSearchPromoProductsRequestV2`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| page | integer (int64) |  | Номер страницы. Пагинация начинается с единицы. |
| pageSize | integer (int64) |  | Размер страницы. |

## Ответы

### 200 — Список товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| products | array<extcampaignListSearchPromoProductsResponseV2Product> |  | Список товаров. |
| products[].bid | number (double) |  | Ставка за 1 заказ (CPO). Единица измерения — процент от цены товара. |
| products[].bidPrice | string |  | Ставка за 1 заказ (CPO) в рублях. |
| products[].bidWithoutAdditive | number (double) |  | Ставка за 1 заказ (CPO) в рублях без участия в акции «Морковск». |
| products[].carrotsAdditive | number (double) |  | Процент, на который участие в акции «Морковск» повышает ставку. |
| products[].carrotsStatus | object (mainpagev1CarrotsStatus) |  |  |
| products[].hint.campaignId | string (uint64) |  | Идентификатор кампании. |
| products[].hint.organisationTitle | string |  | Название организации. |
| products[].imageUrl | string |  | Адрес ссылки на изображение. |
| products[].isSearchPromoAvailable | boolean |  | `true`, если товар не заблокирован в продвижении в оплате за заказ. |
| products[].previousBid.bid | number (double) |  | Предыдущее значение `products.bid`. |
| products[].previousBid.bidPrice | string |  | Предыдущее значение `products.bidPrice`. |
| products[].previousBid.updatedAt | string (date-time) |  | Дата и время последнего изменения ставки. |
| products[].previousVisibilityIndex | string |  | Предыдущее значение `visibilityIndex`. |
| products[].price | string |  | Цена товара. |
| products[].searchPromoStatus | boolean |  | `true`, если включено продвижение товара в оплате за заказ. |
| products[].sku | string (uint64) |  | SKU продвигаемого товара. |
| products[].sourceSku | string |  | Артикул продавца. |
| products[].title | string |  | Название товара. |
| products[].views.previousWeek | string (uint64) |  | Количество просмотров товара за предыдущую неделю. |
| products[].views.thisWeek | string (uint64) |  | Количество просмотров товара за последние 7 дней. |
| products[].visibilityIndex | string |  | Индекс видимости. |
| total | string (uint64) |  | Количество товаров. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
