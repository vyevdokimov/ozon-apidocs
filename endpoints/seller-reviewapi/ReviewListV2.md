---
spec: seller
path: /v2/review/list
method: POST
operation_id: ReviewListV2
tags: [ReviewAPI]
deprecated: false
---

# POST /v2/review/list

**operationId:** `ReviewListV2`  
**Теги:** ReviewAPI  
**Статус:** актуален

**Получить список отзывов**

Доступно для продавцов с подпиской [Управление отзывами](https://seller-edu.ozon.ru/libra/seller-rating/podpiska-upravlenie-otzyvami) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `review.v2.ReviewListV2Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filters.order_status | object (review.v2.ReviewListV2Request.Filters.OrderStatus.Enum) |  |  |
| filters.published_from | string (date-time) |  | Начало периода. Вернутся отзывы, которые созданы после этой даты. |
| filters.published_to | string (date-time) |  | Конец периода. Вернутся отзывы, которые созданы до этой даты. |
| filters.skus | array<string> |  | Идентификатор товара в системе Ozon — SKU. |
| filters.status | object (review.v2.ReviewListV2Request.Filters.Status.Enum) |  |  |
| last_id | string |  | Идентификатор последнего отзыва в ответе. |
| limit | integer (int32) | да | Количество отзывов в ответе. |
| sort_dir | object (review.v2.ReviewListV2Request.SortDir.Enum) |  |  |

## Ответы

### 200 — Список отзывов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | `true`, если в ответе вернули не все отзывы. |
| last_id | string |  | Идентификатор последнего отзыва на странице. |
| reviews | array<review.v2.ReviewListV2Response.Review> |  | Список отзывов. |
| reviews[].comments_amount | integer (int32) |  | Количество комментариев у отзыва. |
| reviews[].id | string |  | Идентификатор отзыва. |
| reviews[].is_rating_participant | boolean |  | `true`, если отзыв участвует в подсчёте рейтинга. |
| reviews[].order_status | object (review.v2.ReviewListV2Response.Review.OrderStatus.Enum) |  |  |
| reviews[].photos_amount | integer (int32) |  | Количество изображений у отзыва. |
| reviews[].published_at | string (date-time) |  | Дата публикации отзыва. |
| reviews[].rating | integer (int32) |  | Оценка отзыва. |
| reviews[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| reviews[].status | object (review.v2.ReviewListV2Response.Review.Status.Enum) |  |  |
| reviews[].text | string |  | Текст отзыва. |
| reviews[].videos_amount | integer (int32) |  | Количество видео у отзыва. |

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
