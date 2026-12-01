---
spec: performance
path: /api/client/campaign/search_promo/v2/bids/set
method: POST
operation_id: ExternalCampaign_SetSearchPromoBidsV2
tags: [Search-Promo]
deprecated: true
---

# POST /api/client/campaign/search_promo/v2/bids/set

**operationId:** `ExternalCampaign_SetSearchPromoBidsV2`  
**Теги:** Search-Promo  
**Статус:** устарел (deprecated)

**Установить ставку на товар**

Если товар ещё не добавлен в продвижение, система добавит его автоматически. В одном запросе можно передать максимум 1000 товаров.

## Параметры

Параметров нет.

## Тело запроса

Схема: `extcampaignSetSearchPromoBidsRequestV2`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| bids | array<extcampaignSetSearchPromoBidsRequestV2Bid> |  | Значения ставок. |
| bids[].bid | number (double) |  | Ставка за 1 заказ (CPO), единица измерения — процент от цены товара. |
| bids[].sku | string (uint64) |  | Идентификатор товара. |

## Ответы

### 200 — Ставка установлена

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| response | array<extcampaignSetSearchPromoBidsResponseV2ResponseCellextcampaignSetSearchPromoBidsResponseV2ResponseCell> |  | Ответ метода. |
| response[].bid | number (double) |  | Значения ставок. |
| response[].error | string |  | Ошибка, из-за которой нельзя обновить ставку. |
| response[].sku | string (uint64) |  | SKU продвигаемого товара. |
| response[].update | boolean |  | `true`, если ставка обновилась. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
