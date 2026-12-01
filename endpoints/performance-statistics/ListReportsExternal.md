---
spec: performance
path: /api/client/statistics/externallist
method: GET
operation_id: ListReportsExternal
tags: [Statistics]
deprecated: false
---

# GET /api/client/statistics/externallist

**operationId:** `ListReportsExternal`  
**Теги:** Statistics  
**Статус:** актуален

**Список отчётов, сгенерированных через API**

Метод для получения списка отчётов, которые сгенерированы через API сервисными аккаунтами.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| page | query | integer (int64) |  | Номер страницы. |
| pageSize | query | integer (int64) |  | Размер страницы. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Список отчётов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<extstatStatisticsReportsListItem> |  | Список отчётов. |
| items[].campaigns | array<StatisticsReportsListItemCampaign> |  | Список кампаний. |
| items[].campaigns | array<StatisticsReportsListItemCampaign> |  | Список кампаний. |
| items[].meta.UUID | string |  | Уникальный идентификатор запроса, для которого производилась проверка. |
| items[].meta.state | object (extstatStatisticsRequestState) |  |  |
| items[].meta.createdAt | string (date-time) |  | Дата и время получения запроса сервером, часовой пояс UTC. |
| items[].meta.updatedAt | string (date-time) |  | Дата и время последнего обновления состояния запроса, часовой пояс UTC. |
| items[].meta.request | object (extstatStatisticsRequest) |  |  |
| items[].meta.error | string |  | Краткое описание возникшей ошибки. Поле присутствует, если выполнение запроса завершилось ошибкой. |
| items[].meta.link | string |  | Относительная ссылка на отчёт в формате CSV. Поле присутствует, если запрос выполнен успешно. |
| items[].meta.kind | string |  | Тип запрашиваемого отчёта: - `STATS` — отчёт по кампании; - `SEARCH_PHRASES` — отчёт по поисковым фразам и по категории товаров; - `ATTRIBUTION` — отчёт по заказам для оплаты за заказ; - `VIDEO` — отчёт по показам видеобаннера. |
| items[].name | string |  | Название отчёта. |
| total | string (uint64) |  | Количество отчётов. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
