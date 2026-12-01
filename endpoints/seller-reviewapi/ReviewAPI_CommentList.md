---
spec: seller
path: /v1/review/comment/list
method: POST
operation_id: ReviewAPI_CommentList
tags: [ReviewAPI]
deprecated: false
---

# POST /v1/review/comment/list

**operationId:** `ReviewAPI_CommentList`  
**Теги:** ReviewAPI  
**Статус:** актуален

**Получить список комментариев на отзыв**

Доступно для продавцов с подпиской [Управление отзывами](https://seller-edu.ozon.ru/libra/seller-rating/podpiska-upravlenie-otzyvami) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro). Метод возвращает информацию по комментариям на отзывы, которые прошли модерацию.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1CommentListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.published_from | string (date-time) |  | Начало периода. Вернутся отзывы, которые созданы после этой даты. |
| filter.published_to | string (date-time) |  | Конец периода. Вернутся отзывы, которые созданы до этой даты. |
| filter.sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| limit | integer (int32) | да | Ограничение значений в ответе. Минимум — 20. Максимум — 100. |
| offset | integer (int32) |  | Количество элементов, которое будет пропущено с начала списка в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. |
| review_id | string |  | Идентификатор отзыва. |
| sort_dir | object (v1CommentSort) |  |  |

## Ответы

### 200 — Информация о комментариях на отзыв

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| comments | array<CommentListResponseComment> |  | Информация о комментарии. |
| comments[].deviation_reason | string |  | Причина отклонения на модерации. |
| comments[].dislikes_amount | integer (int32) |  | Количество дизлайков. |
| comments[].id | string |  | Идентификатор комментария. |
| comments[].is_official | boolean |  | `true`, если комментарий оставило официальное лицо, `false` — покупатель. |
| comments[].is_owner | boolean |  | `true`, если комментарий оставил продавец, `false` — покупатель. |
| comments[].is_published | boolean |  | `true`, если комментарий опубликован. |
| comments[].is_rejected | boolean |  | `true`, если комментарий отклонён. |
| comments[].likes_amount | integer (int32) |  | Количество лайков. |
| comments[].parent_comment_id | string |  | Идентификатор родительского комментария, на который нужно ответить. |
| comments[].published_at | string (date-time) |  | Дата публикации комментария. |
| comments[].text | string |  | Текст комментария. |
| offset | integer (int32) |  | Количество элементов в выдаче. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
