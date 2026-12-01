---
spec: seller
path: /v1/review/info
method: POST
operation_id: ReviewAPI_ReviewInfo
tags: [ReviewAPI]
deprecated: true
---

# POST /v1/review/info

**operationId:** `ReviewAPI_ReviewInfo`  
**Теги:** ReviewAPI  
**Статус:** устарел (deprecated)

**Получить информацию об отзыве**

Метод устаревает. Переключитесь на /v2/review/info . Доступно для продавцов с подпиской [Управление отзывами](https://seller-edu.ozon.ru/libra/seller-rating/podpiska-upravlenie-otzyvami) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro).

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1ReviewInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| review_id | string | да | Идентификатор отзыва. |

## Ответы

### 200 — Информация об отзыве

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| comments_amount | integer (int32) |  | Количество комментариев к отзыву. |
| dislikes_amount | integer (int32) |  | Количество дизлайков на отзыве. |
| id | string |  | Идентификатор отзыва. |
| is_rating_participant | boolean |  | `true`, если отзыв участвует в подсчёте рейтинга. |
| likes_amount | integer (int32) |  | Количество лайков на отзыве. |
| order_status | string |  | Статус заказа, на который покупатель оставил отзыв: - `DELIVERED` — доставлен, - `CANCELLED` — отменён. |
| photos | array<ReviewInfoResponsePhoto> |  | Информация об изображении. |
| photos[].height | integer (int32) |  | Высота. |
| photos[].url | string |  | Ссылка на изображение. |
| photos[].width | integer (int32) |  | Ширина. |
| photos_amount | integer (int32) |  | Количество изображений у отзыва. |
| published_at | string (date-time) |  | Дата публикации отзыва. |
| rating | integer (int32) |  | Оценка отзыва. |
| sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| status | string |  | Статус отзыва: - `UNPROCESSED` — не обработан, - `PROCESSED` — обработан. |
| text | string |  | Текст отзыва. |
| videos | array<ReviewInfoResponseVideo> |  | Информация о видео. |
| videos[].height | integer (int64) |  | Высота. |
| videos[].preview_url | string |  | Ссылка на превью видео. |
| videos[].short_video_preview_url | string |  | Ссылка на короткое видео. |
| videos[].url | string |  | Ссылка на видео. |
| videos[].width | integer (int64) |  | Ширина. |
| videos_amount | integer (int32) |  | Количество видео у отзыва. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
