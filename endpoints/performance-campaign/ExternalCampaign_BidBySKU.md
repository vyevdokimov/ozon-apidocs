---
spec: performance
path: /api/client/min/sku
method: POST
operation_id: ExternalCampaign_BidBySKU
tags: [Campaign]
deprecated: false
---

# POST /api/client/min/sku

**operationId:** `ExternalCampaign_BidBySKU`  
**Теги:** Campaign  
**Статус:** актуален

**Минимальная ставка для товаров по SKU**

Используйте метод, чтобы узнать минимальную ставку для одного или нескольких товаров по SKU.

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Размер минимальной ставки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| minBids | array<BidBySKUResponseBidSKU> |  | Информация о минимальных ставках. |
| minBids[].bid | number (double) |  | Размер ставки. |
| minBids[].sku | string (uint64) |  | Идентификатор товара: Ozon ID или SKU. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
