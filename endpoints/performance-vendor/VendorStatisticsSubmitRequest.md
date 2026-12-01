---
spec: performance
path: /api/client/vendors/statistics
method: POST
operation_id: VendorStatisticsSubmitRequest
tags: [Vendor]
deprecated: false
---

# POST /api/client/vendors/statistics

**operationId:** `VendorStatisticsSubmitRequest`  
**Теги:** Vendor  
**Статус:** актуален

**Отчёт с аналитикой внешнего трафика**

Метод для запуска формирования отчёта с аналитикой внешнего трафика. Разница между `dateFrom` и `dateTo` должна быть не больше трёх месяцев. Если разница больше, отчёт сформируется за 3 месяца с даты, указанной в `dateFrom`.

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| UUID | string |  | Уникальный идентификатор отправленного запроса. Чтобы проверить статус формирования отчёта: - если `vendor = false` — используйте метод [/api/client/statistics/{UUID}](#operation/StatisticsCheck); - `vendor = true` — используйте метод [/api/client/vendors/statistics/{UUID}](#operation/VendorStatisticsCheck). Скачайте отчёт методом [/api/client/statistics/report](#operation/DownloadStatistics). |
| vendor | boolean |  | `true`, если запрашивается отчёт с аналитикой внешнего трафика. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
