---
spec: seller
path: /v2/review/info
method: POST
operation_id: ReviewInfoV2
tags: [ReviewAPI]
deprecated: false
---

# POST /v2/review/info

**operationId:** `ReviewInfoV2`  
**Теги:** ReviewAPI  
**Статус:** актуален

**Получить информацию по отзыву**

Доступно для продавцов с подпиской [Управление отзывами](https://seller-edu.ozon.ru/libra/seller-rating/podpiska-upravlenie-otzyvami) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `review.v2.ReviewInfoV2Request`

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
| order_status | object (review.v2.ReviewInfoV2Response.OrderStatus.Enum) |  |  |
| photos | array<review.v2.ReviewInfoV2Response.Photo> |  | Информация об изображениях. |
| photos[].height | integer (int32) |  | Высота. |
| photos[].url | string |  | Ссылка на изображение. |
| photos[].width | integer (int32) |  | Ширина. |
| photos_amount | integer (int32) |  | Количество изображений у отзыва. |
| published_at | string (date-time) |  | Дата публикации отзыва. |
| rating | integer (int32) |  | Оценка отзыва. |
| sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| status | object (review.v2.ReviewInfoV2Response.Status.Enum) |  |  |
| text | string |  | Текст отзыва. |
| videos | array<review.v2.ReviewInfoV2Response.Video> |  | Информация о видео. |
| videos[].height | integer (int64) |  | Высота. |
| videos[].preview_url | string |  | Ссылка на превью видео. |
| videos[].short_video_preview_url | string |  | Ссылка на короткое видео. |
| videos[].url | string |  | Ссылка на видео. |
| videos[].width | integer (int64) |  | Ширина. |
| videos_amount | integer (int32) |  | Количество видео у отзыва. |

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
