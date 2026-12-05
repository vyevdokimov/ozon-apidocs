---
spec: seller
path: /v1/analytics/product-queries/details
method: POST
operation_id: AnalyticsAPI_AnalyticsProductQueriesDetails
tags: [Premium]
deprecated: false
---

# POST /v1/analytics/product-queries/details

**operationId:** `AnalyticsAPI_AnalyticsProductQueriesDetails`  
**Теги:** Premium  
**Статус:** актуален

**Получить детализацию запросов по товару**

Используйте метод, чтобы получить данные по запросам на конкретный товар. Полная аналитика доступна с подпиской [Premium](https://seller-edu.ozon.ru/seller-rating/about-rating/premium-program), [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro). Без подписки вы можете посмотреть часть показателей. Метод аналогичен просмотру данных по товару на вкладке **Товары в поиске → Запросы моего товара** в личном кабинете. Аналитику по запросам можно проверить за опр…

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1AnalyticsProductQueriesDetailsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_from | string (date-time) | да | Дата начала формирования аналитики. |
| date_to | string (date-time) |  | Дата окончания формирования аналитики. |
| limit_by_sku | integer (int32) | да | Лимит числа запросов по одному SKU. Максимум — 15 запросов. |
| page | integer (int32) |  | Номер страницы, возвращаемой в запросе. Минимум — 0. |
| page_size | integer (int32) | да | Количество элементов на странице. Максимум — 100. |
| skus | array<string> | да | Список SKU, идентификаторов товара в системе Ozon. По ним вернётся аналитика по запросам. Максимум — 1000 SKU. |
| sort_by | object (v1AnalyticsProductQueriesDetailsRequestSortBy) |  |  |
| sort_dir | object (v1AnalyticsProductQueriesDetailsRequestSortDir) |  |  |

## Ответы

### 200 — Информация о запросах по конкретному товару

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| analytics_period.date_from | string |  | Дата начала формирования аналитики. |
| analytics_period.date_to | string |  | Дата окончания формирования аналитики. |
| page_count | integer (int64) |  | Количество страниц. |
| queries | array<AnalyticsProductQueriesDetailsResponseQuery> |  | Список запросов. |
| queries[].currency | string |  | Валюта. |
| queries[].gmv | number (float) |  | Продажи по запросам. |
| queries[].order_count | integer (int64) |  | Количество заказов по запросу. |
| queries[].position | number (float) |  | Средняя позиция товара. Доступно только с подпиской [Premium](https://seller-edu.ozon.ru/seller-rating/about-rating/premium-program) или [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus), иначе поле вернётся пустым. |
| queries[].query | string |  | Текст запроса. |
| queries[].query_index | integer (int64) |  | Порядковый номер запроса. |
| queries[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| queries[].unique_search_users | integer (int64) |  | Количество покупателей, которые искали ваш товар на Ozon. |
| queries[].unique_view_users | integer (int64) |  | Количество покупателей, которые увидели ваш товар на Ozon. Доступно только с подпиской [Premium](https://seller-edu.ozon.ru/seller-rating/about-rating/premium-program) или [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus), иначе поле вернётся пустым. |
| queries[].view_conversion | number (float) |  | Конверсия из просмотра товара. Доступно только с подпиской [Premium](https://seller-edu.ozon.ru/seller-rating/about-rating/premium-program) или [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus), иначе поле вернётся пустым. |
| total | integer (int64) |  | Общее количество запросов. |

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
