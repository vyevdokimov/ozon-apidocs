---
spec: performance
path: /api/client/statistics/phrases
method: POST
operation_id: ExternalStatistics_StatisticsPhrasesSubmitRequest2
tags: [Statistics]
deprecated: false
---

# POST /api/client/statistics/phrases

**operationId:** `ExternalStatistics_StatisticsPhrasesSubmitRequest2`  
**Теги:** Statistics  
**Статус:** актуален

**Отчёт по поисковым запросам**

Метод находится на стадии тестирования. Отчёт можно сформировать только для кампаний с оплатой за клик с признаком `placement = PLACEMENT_TOP_PROMOTION`. Чтобы запросить отчёт в формате JSON, добавьте в адрес метода `/json` и отправьте запрос по адресу `/api/client/statistics/phrases/json`.

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Отчёт по поисковым запросам

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| UUID | string |  | Уникальный идентификатор отправленного запроса. По нему можно [проверить статус формирования отчёта](#operation/StatisticsCheck) и [скачать отчёт](#operation/DownloadStatistics). |
| vendor | boolean |  | `true`, если запрашивается отчёт с аналитикой внешнего трафика. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
