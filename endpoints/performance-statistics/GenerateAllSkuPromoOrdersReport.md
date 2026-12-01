---
spec: performance
path: /api/client/statistics/all_sku_promo/orders/generate
method: GET
operation_id: GenerateAllSkuPromoOrdersReport
tags: [Statistics]
deprecated: false
---

# GET /api/client/statistics/all_sku_promo/orders/generate

**operationId:** `GenerateAllSkuPromoOrdersReport`  
**Теги:** Statistics  
**Статус:** актуален

**Получить отчёт по заказам в оплате за заказ — все товары**

В параметрах запроса `timeBounds.from` и `timeBounds.to` укажите промежуток времени. Performance API асинхронный. Поэтому в результате запроса будет не сам отчёт, а уникальный идентификатор отправленного запроса, с помощью которого можно [проверить статус формирования отчёта](#operation/StatisticsCheck) и [скачать отчёт в формате CSV](#operation/DownloadStatistics). Чтобы запросить отчёт в формате JSON, добавьте `/json` в адрес метода: `/api/client/statistics/all_sku_promo/orders/generate/json`. Отчёт содержит: - период отчёта; - дату; - идентификатор заказа; - номер заказа; - SKU; - SKU прод…

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| timeBounds.from | query | string (date-time) |  | Начальная дата периода отчёта в формате RFC 3339. |
| timeBounds.to | query | string (date-time) |  | Конечная дата периода отчёта в формате RFC 3339. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Статистика по кампании

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| UUID | string |  | Уникальный идентификатор отправленного запроса. По нему можно [проверить статус формирования отчёта](#operation/StatisticsCheck) и [скачать отчёт](#operation/DownloadStatistics). |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
