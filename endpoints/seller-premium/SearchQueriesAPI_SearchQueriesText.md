---
spec: seller
path: /v1/search-queries/text
method: POST
operation_id: SearchQueriesAPI_SearchQueriesText
tags: [Premium]
deprecated: false
---

# POST /v1/search-queries/text

**operationId:** `SearchQueriesAPI_SearchQueriesText`  
**Теги:** Premium  
**Статус:** актуален

**Получить список поисковых запросов по тексту**

Доступно для продавцов с подпиской [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SearchQueriesTextRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| limit | string (int64) | да | Количество значений на странице. |
| offset | string (int64) | да | Количество элементов, которое будет пропущено в ответе. |
| sort_by | object (SearchQueriesTextRequestSortBy) |  |  |
| sort_dir | object (SearchQueriesTextRequestSortDir) |  |  |
| text | string | да | Поиск по тексту. |

## Ответы

### 200 — Список поисковых запросов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| offset | string (int64) |  | Количество поисковых запросов на странице. |
| search_queries | array<v1SearchQueriesTextResponseSearchQuery> |  | Информация о поисковых запросах. |
| search_queries[].add_to_cart | number (float) |  | Количество покупателей, которые добавили хотя бы 1 товар в корзину. |
| search_queries[].avg_price | number (float) |  | Средняя цена товаров в рублях. |
| search_queries[].client_count | number (float) |  | Количество покупателей, которые искали товар по этому запросу. |
| search_queries[].conversion_to_cart | number (float) |  | Процент покупателей, которые добавили хотя бы 1 товар в корзину. |
| search_queries[].items_views | number (float) |  | Количество просмотров по товарам. |
| search_queries[].query | string |  | Поисковый запрос. |
| search_queries[].sellers_count | number (float) |  | Среднее количество продавцов, чьи товары посмотрели покупатели по этому запросу. |
| total | string (int64) |  | Общее количество поисковых запросов. |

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
