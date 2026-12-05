---
spec: seller
path: /v1/analytics/product-queries
method: POST
operation_id: AnalyticsAPI_AnalyticsProductQueries
tags: [Premium]
deprecated: false
---

# POST /v1/analytics/product-queries

**operationId:** `AnalyticsAPI_AnalyticsProductQueries`  
**Теги:** Premium  
**Статус:** актуален

**Получить информацию о запросах моих товаров**

Используйте метод, чтобы получить данные о запросах ваших товаров. Полная аналитика доступна с подпиской [Premium](https://seller-edu.ozon.ru/seller-rating/about-rating/premium-program), [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro). Без подписки вы можете посмотреть часть показателей. Метод аналогичен вкладке **Товары в поиске → Запросы моего товара** в личном кабинете. Аналитику по запросам можно проверить за определённые даты. Для этого укажите инт…

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1AnalyticsProductQueriesRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_from | string (date-time) | да | Дата начала формирования аналитики. |
| date_to | string (date-time) |  | Дата окончания формирования аналитики. |
| page | integer (int32) |  | Индекс страницы, которую возвращает запрос. |
| page_size | integer (int32) | да | Количество элементов на странице. |
| skus | array<string> | да | Список SKU, идентификаторов товара в системе Ozon. По ним вернётся аналитика по запросам. Максимум — 1000 SKU. |
| sort_by | object (AnalyticsProductQueriesRequestSortBy) |  |  |
| sort_dir | object (AnalyticsProductQueriesRequestSortDir) |  |  |

## Ответы

### 200 — Информация о запросах моих товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| analytics_period.date_from | string |  | Дата начала формирования аналитики. |
| analytics_period.date_to | string |  | Дата окончания формирования аналитики. |
| items | array<v1AnalyticsProductQueriesResponseItem> |  | Список товаров. |
| items[].category | string |  | Название категории. |
| items[].currency | string |  | Валюта. |
| items[].gmv | number (float) |  | Продажи по запросам. |
| items[].name | string |  | Название товара. |
| items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| items[].position | number (float) |  | Средняя позиция товара. Доступно только с подпиской [Premium](https://seller-edu.ozon.ru/seller-rating/about-rating/premium-program) или [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus), иначе поле вернётся пустым. |
| items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| items[].unique_search_users | integer (int64) |  | Количество покупателей, которые искали ваш товар на Ozon. |
| items[].unique_view_users | integer (int64) |  | Количество покупателей, которые увидели ваш товар на Ozon. Доступно только с подпиской [Premium](https://seller-edu.ozon.ru/seller-rating/about-rating/premium-program) или [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus), иначе поле вернётся пустым. |
| items[].view_conversion | number (float) |  | Конверсия из просмотра товара. Доступно только с подпиской [Premium](https://seller-edu.ozon.ru/seller-rating/about-rating/premium-program) или [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus), иначе поле вернётся пустым. |
| page_count | integer (int64) |  | Количество страниц. |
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
