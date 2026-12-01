---
spec: performance
path: /api/client/statistics/products/sku
method: POST
operation_id: SearchPromoProductsSKUStatistics2
tags: [Statistics]
deprecated: false
---

# POST /api/client/statistics/products/sku

**operationId:** `SearchPromoProductsSKUStatistics2`  
**Теги:** Statistics  
**Статус:** актуален

**Получить статистику по товарам в оплате за клик**

Не расходует лимиты Performance API.

## Параметры

Параметров нет.

## Тело запроса

Схема: `extstatisticsSearchPromoProductsSKUStatisticsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| campaignIds | array<string> |  | Список идентификаторов кампаний. |
| dateFrom | string |  | Дата начала периода статистики, не раньше предыдущего дня. |
| dateTo | string |  | Дата окончания периода статистики. |

## Ответы

### 200 — Статистика по товарам

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| rows | array<SearchPromoProductsSKUStatisticsResponseRow> |  | Статистика по товарам. |
| rows[].avgCpc | string |  | Средняя стоимость клика в рублях. |
| rows[].campaignId | string (uint64) |  | Идентификатор кампании. |
| rows[].clicks | string (uint64) |  | Количество кликов. |
| rows[].ctr | number (double) |  | Отношение числа кликов к числу показов — CTR. |
| rows[].date | string |  | Дата, за которую посчитана статистика. |
| rows[].dateAdded | string (date-time) |  | Дата добавления кампании. |
| rows[].drr | number (double) |  | Доля рекламных расходов — ДРР. |
| rows[].expense | string |  | Расход в рублях. |
| rows[].modelOrders | string (uint64) |  | Количество заказов модели. |
| rows[].modelSales | string |  | Стоимость заказов модели в рублях. |
| rows[].orders | string (uint64) |  | Количество заказов. |
| rows[].price | string |  | Цена товара в рублях. |
| rows[].sales | string |  | Стоимость заказов в рублях. |
| rows[].sku | string (uint64) |  | Идентификатор товара в системе Ozon — SKU. |
| rows[].toCart | string (uint64) |  | Количество добавлений товара в корзину. |
| rows[].views | string (uint64) |  | Количество показов. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
