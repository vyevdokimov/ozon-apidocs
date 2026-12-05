---
spec: seller
path: /v1/question/answer/delete
method: POST
operation_id: QuestionAnswer_Delete
tags: [Questions&Answers]
deprecated: false
---

# POST /v1/question/answer/delete

**operationId:** `QuestionAnswer_Delete`  
**Теги:** Questions&Answers  
**Статус:** актуален

**Удалить ответ на вопрос**

Доступно для продавцов с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1QuestionAnswerDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| answer_id | string | да | Идентификатор ответа. |
| sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |

## Ответы

### 200 — Ответ удалён


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | string |  | Дополнительная информация об ошибке. |
| message | string |  | Описание ошибки. |
