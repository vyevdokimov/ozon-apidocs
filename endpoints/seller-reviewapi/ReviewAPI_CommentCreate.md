---
spec: seller
path: /v1/review/comment/create
method: POST
operation_id: ReviewAPI_CommentCreate
tags: [ReviewAPI]
deprecated: false
---

# POST /v1/review/comment/create

**operationId:** `ReviewAPI_CommentCreate`  
**Теги:** ReviewAPI  
**Статус:** актуален

**Оставить комментарий на отзыв**

Доступно для продавцов с подпиской [Управление отзывами](https://seller-edu.ozon.ru/libra/seller-rating/podpiska-upravlenie-otzyvami) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro).

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1CommentCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| mark_review_as_processed | boolean |  | Обновление статуса у отзыва: - `true` — статус изменится на `Processed`. - `false` — статус не изменится. |
| parent_comment_id | string |  | Идентификатор родительского комментария, на который вы отвечаете. |
| review_id | string | да | Идентификатор отзыва. |
| text | string | да | Текст комментария. |

## Ответы

### 200 — Комментарий создан

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| comment_id | string |  | Идентификатор комментария. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
