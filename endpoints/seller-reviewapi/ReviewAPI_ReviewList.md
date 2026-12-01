---
spec: seller
path: /v1/review/list
method: POST
operation_id: ReviewAPI_ReviewList
tags: [ReviewAPI]
deprecated: true
---

# POST /v1/review/list

**operationId:** `ReviewAPI_ReviewList`  
**Теги:** ReviewAPI  
**Статус:** устарел (deprecated)

**Получить список отзывов**

Метод устаревает. Переключитесь на /v2/review/list . Доступно для продавцов с подпиской [Управление отзывами](https://seller-edu.ozon.ru/libra/seller-rating/podpiska-upravlenie-otzyvami) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro). Метод не возвращает параметры «Достоинства» и «Недостатки», если они есть в отзывах на товар. Эти параметры устарели, в новых отзывах их нет.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1ReviewListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| last_id | string |  | Идентификатор последнего отзыва на странице. |
| limit | integer (int32) | да | Количество отзывов в ответе. Минимум — 20, максимум — 100. |
| sort_dir | string |  | Направление сортировки: - `ASC` — по возрастанию, - `DESC` — по убыванию. |
| status | string |  | Статусы отзывов: - `ALL` — все, - `UNPROCESSED` — необработанные, - `PROCESSED` — обработанные. |

## Ответы

### 200 — Список отзывов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | `true`, если в ответе вернули не все отзывы. |
| last_id | string |  | Идентификатор последнего отзыва на странице. |
| reviews | array<ReviewListResponseReview> |  | Информация об отзыве. |
| reviews[].comments_amount | integer (int32) |  | Количество комментариев у отзыва. |
| reviews[].id | string |  | Идентификатор отзыва. |
| reviews[].is_rating_participant | boolean |  | `true`, если отзыв участвует в подсчёте рейтинга. |
| reviews[].order_status | string |  | Статус заказа, на который покупатель оставил отзыв: - `DELIVERED` — доставлен, - `CANCELLED` — отменён. |
| reviews[].photos_amount | integer (int32) |  | Количество изображений у отзыва. |
| reviews[].published_at | string (date-time) |  | Дата публикации отзыва. |
| reviews[].rating | integer (int32) |  | Оценка отзыва. |
| reviews[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| reviews[].status | string |  | Статус отзыва: - `UNPROCESSED` — не обработан, - `PROCESSED` — обработан. |
| reviews[].text | string |  | Текст отзыва. |
| reviews[].videos_amount | integer (int32) |  | Количество видео у отзыва. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
