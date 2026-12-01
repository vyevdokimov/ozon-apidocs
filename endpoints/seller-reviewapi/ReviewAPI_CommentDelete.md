---
spec: seller
path: /v1/review/comment/delete
method: POST
operation_id: ReviewAPI_CommentDelete
tags: [ReviewAPI]
deprecated: true
---

# POST /v1/review/comment/delete

**operationId:** `ReviewAPI_CommentDelete`  
**Теги:** ReviewAPI  
**Статус:** устарел (deprecated)

**Удалить комментарий на отзыв**

Метод устаревает. Переключитесь на /v2/review/comment/delete . Доступно для продавцов с подпиской [Управление отзывами](https://seller-edu.ozon.ru/libra/seller-rating/podpiska-upravlenie-otzyvami) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro).

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1CommentDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| comment_id | string | да | Идентификатор комментария. |

## Ответы

### 200 — Комментарий удалён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| — | object |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
