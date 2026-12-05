---
spec: seller
path: /v1/question/answer/create
method: POST
operation_id: QuestionAnswer_Create
tags: [Questions&Answers]
deprecated: false
---

# POST /v1/question/answer/create

**operationId:** `QuestionAnswer_Create`  
**Теги:** Questions&Answers  
**Статус:** актуален

**Создать ответ на вопрос**

Доступно для продавцов с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1QuestionAnswerCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| question_id | string | да | Идентификатор вопроса. |
| sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |
| text | string | да | Текст ответа объёмом от 2 до 3000 символов. |

## Ответы

### 200 — Идентификатор ответа на вопрос

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| answer_id | string |  | Идентификатор ответа на вопрос. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | string |  | Дополнительная информация об ошибке. |
| message | string |  | Описание ошибки. |
