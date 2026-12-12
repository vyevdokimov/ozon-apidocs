---
spec: seller
path: /v1/analytics/data
method: POST
operation_id: AnalyticsAPI_AnalyticsGetData
tags: [Premium]
deprecated: false
---

# POST /v1/analytics/data

**operationId:** `AnalyticsAPI_AnalyticsGetData`  
**Теги:** Premium  
**Статус:** актуален

**Данные аналитики**

Укажите период и метрики, которые нужно посчитать. В ответе будет аналитика, сгруппированная по параметру `dimensions`. Для продавцов без подписки [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus): - доступны данные за последние 3 месяца; - есть ограничения по способам группировки данных и метрикам; - есть лимит на 50 запросов в сутки. Для продавцов с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro)…

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `analyticsAnalyticsGetDataRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_from | string | да | Дата, с которой будут данные в отчёте. Если у вас нет Premium-подписки, укажите дату в пределах последних трёх месяцев. |
| date_to | string | да | Дата, по которую будут данные в отчёте. |
| dimension | array<seller_serviceanalyticsDimension> | да | Группировка данных в отчёте. Способы группировки, доступные всем продавцам: - `unknownDimension` — неизвестное измерение; - `sku` — идентификатор товара; - `spu` — идентификатор товара — объединённая карточка; - `day` — день; - `week` — неделя; - `month` — месяц. Способы группировки, доступные только продавцам с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus): - `year` — год; - `category1` — категория первого уровня; - `category2` — категория второго уровня; - `brand` — бренд; - `modelID` — модель; - `descriptionType` — тип товара. |
| dimension | array<seller_serviceanalyticsDimension> |  | Группировка данных в отчёте. Способы группировки, доступные всем продавцам: - `unknownDimension` — неизвестное измерение; - `sku` — идентификатор товара; - `spu` — идентификатор товара — объединённая карточка; - `day` — день; - `week` — неделя; - `month` — месяц. Способы группировки, доступные только продавцам с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus): - `year` — год; - `category1` — категория первого уровня; - `category2` — категория второго уровня; - `brand` — бренд; - `modelID` — модель; - `descriptionType` — тип товара. |
| filters | array<analyticsFilter> |  | Фильтры. |
| filters[].key | string |  | Параметр сортировки. Можно передать любой атрибут из параметров `dimension` и `metric`, кроме атрибута `brand`. |
| filters[].op | object (FilterOp) |  |  |
| filters[].value | string |  | Значение для сравнения. |
| limit | integer (int64) | да | Количество значений в ответе: - максимум — 1000, - минимум — 1. |
| metrics | array<analyticsMetric> | да | Укажите до 14 метрик. Если их будет больше, вы получите ошибку с кодом `InvalidArgument`. Список метрик, по которым будет сформирован отчёт. Метрики, доступные всем продавцам: - `revenue` — заказано на сумму, - `ordered_units` — заказано товаров. Метрики, доступные только продавцам с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus): - `unknown_metric` — неизвестная метрика. - `hits_view_search` — показы в поиске и в категории. - `hits_view_pdp` — показы на карточке товара. - `hits_view` — всего показов. - `hits_tocart_search` — в корзин… |
| metrics | array<analyticsMetric> |  | Укажите до 14 метрик. Если их будет больше, вы получите ошибку с кодом `InvalidArgument`. Список метрик, по которым будет сформирован отчёт. Метрики, доступные всем продавцам: - `revenue` — заказано на сумму, - `ordered_units` — заказано товаров. Метрики, доступные только продавцам с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus): - `unknown_metric` — неизвестная метрика. - `hits_view_search` — показы в поиске и в категории. - `hits_view_pdp` — показы на карточке товара. - `hits_view` — всего показов. - `hits_tocart_search` — в корзин… |
| offset | integer (int64) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. |
| sort | array<analyticsSorting> |  | Настройки сортировки отчёта. |
| sort[].key | string |  | Метрика, по которой будет отсортирован результат запроса. |
| sort[].order | object (SortingOrder) |  |  |

## Ответы

### 200 — Данные аналитики

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.data | array<analyticsDataRow> |  | Массив данных. |
| result.data[].dimensions | array<analyticsDataRowDimension> |  | Группировка данных в отчёте. |
| result.data[].metrics | array<number> |  | Список значений метрики. |
| result.totals | array<number> |  | Итоговые и средние значения метрик. |
| timestamp | string |  | Время создания отчёта. |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
