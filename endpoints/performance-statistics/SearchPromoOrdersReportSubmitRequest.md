---
spec: performance
path: /api/client/statistic/orders/generate
method: POST
operation_id: SearchPromoOrdersReportSubmitRequest
tags: [Statistics]
deprecated: false
---

# POST /api/client/statistic/orders/generate

**operationId:** `SearchPromoOrdersReportSubmitRequest`  
**Теги:** Statistics  
**Статус:** актуален

**Получить отчёт по заказам в оплате за заказ — выбранные товары**

В параметрах запроса `from` и `to` укажите промежуток времени. Performance API асинхронный. Поэтому в результате запроса будет не сам отчёт, а уникальный идентификатор отправленного запроса, с помощью которого можно [проверить статус формирования отчёта](#operation/StatisticsCheck) и [скачать отчёт в формате CSV](#operation/DownloadStatistics). Чтобы запросить отчёт в формате JSON, добавьте `/json` в адрес метода: `/api/client/statistic/orders/generate/json`. Отчёт содержит: - период отчёта; - дату; - ID заказа; - номер заказа; - SKU; - SKU продвигаемого товара; - артикул; - наименование; - и…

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
