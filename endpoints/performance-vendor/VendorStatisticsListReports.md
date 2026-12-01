---
spec: performance
path: /api/client/vendors/statistics/list
method: GET
operation_id: VendorStatisticsListReports
tags: [Vendor]
deprecated: false
---

# GET /api/client/vendors/statistics/list

**operationId:** `VendorStatisticsListReports`  
**Теги:** Vendor  
**Статус:** актуален

**Список запрошенных отчётов с аналитикой внешнего трафика**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| page | query | integer (int64) |  | Номер страницы. |
| pageSize | query | integer (int64) |  | Размер страницы. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Отчёты

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<VendorStatisticsReportsListItem> |  | Информация об отчётах. |
| total | string (uint64) |  | Количество отчётов. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
