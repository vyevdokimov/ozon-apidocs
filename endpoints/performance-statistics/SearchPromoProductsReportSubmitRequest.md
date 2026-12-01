---
spec: performance
path: /api/client/statistic/products/generate
method: POST
operation_id: SearchPromoProductsReportSubmitRequest
tags: [Statistics]
deprecated: false
---

# POST /api/client/statistic/products/generate

**operationId:** `SearchPromoProductsReportSubmitRequest`  
**Теги:** Statistics  
**Статус:** актуален

**Получить отчёт по товарам в оплате за заказ — выбранные товары**

В параметрах запроса `from` и `to` укажите промежуток времени. Performance API асинхронный. Поэтому в результате запроса будет не сам отчёт, а уникальный идентификатор отправленного запроса, с помощью которого можно [проверить статус формирования отчёта](#operation/StatisticsCheck) и [скачать отчёт в формате CSV](#operation/DownloadStatistics). Чтобы запросить отчёт в формате JSON, добавьте `/json` в адрес метода: `/api/client/statistic/products/generate/json`. Отчёт содержит: - период отчёта; - SKU; - артикул; - наименование; - категорию; - продвижение; - цену товара, ₽; - ставку, %; - ставк…

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Статистика по кампании

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| UUID | string |  | Уникальный идентификатор отправленного запроса. По нему можно [проверить статус формирования отчёта](#operation/StatisticsCheck) и [скачать отчёт](#operation/DownloadStatistics). |
| vendor | boolean |  | `true`, если запрашивается отчёт с аналитикой внешнего трафика. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
