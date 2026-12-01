---
spec: performance
path: /api/client/statistics/attribution
method: POST
operation_id: AttributionSubmitRequest
tags: [Statistics]
deprecated: false
---

# POST /api/client/statistics/attribution

**operationId:** `AttributionSubmitRequest`  
**Теги:** Statistics  
**Статус:** актуален

**Отчёт по заказам**

Метод для получения отчёта по заказам на баннеры. В запросе укажите временной промежуток с помощью полей `from` и `to` или `dateFrom` и `dateTo`. Если заполнены все четыре поля, в ответе будет статистика по временному промежутку из полей `dateFrom` и `dateTo`. Performance API асинхронный. Поэтому в результате запроса будет не сам отчёт, а уникальный идентификатор отправленного запроса, с помощью которого можно [проверить статус формирования отчёта](#operation/StatisticsCheck) и [скачать отчёт](#operation/DownloadStatistics). Формат отчёта — CSV. Отчёт содержит: - название, - идентификатор кам…

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Отчёт по заказам

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| UUID | string |  | Уникальный идентификатор отправленного запроса. По нему можно [проверить статус формирования отчёта](#operation/StatisticsCheck) и [скачать отчёт](#operation/DownloadStatistics). |
| vendor | boolean |  | `true`, если запрашивается отчёт с аналитикой внешнего трафика. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
