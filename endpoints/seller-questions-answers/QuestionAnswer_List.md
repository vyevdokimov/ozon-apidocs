---
spec: seller
path: /v1/question/answer/list
method: POST
operation_id: QuestionAnswer_List
tags: [Questions&Answers]
deprecated: false
---

# POST /v1/question/answer/list

**operationId:** `QuestionAnswer_List`  
**Теги:** Questions&Answers  
**Статус:** актуален

**Список ответов на вопрос**

Доступно для продавцов с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1QuestionAnswerListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| last_id | object |  | Идентификатор последнего значения на странице. Если запрос первый, оставьте поле пустым. Для следующих значений указывайте `last_id` из ответа предыдущего запроса. |
| question_id | string | да | Идентификатор вопроса. |
| sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |

## Ответы

### 200 — Список ответов на вопрос

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| answers | array<v1QuestionAnswerListResponseAnswers> |  | Ответы. |
| last_id | string |  | Идентификатор последнего значения на странице. Чтобы получить следующие значения, передайте полученное значение в следующем запросе в параметре `last_id`. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | string |  | Дополнительная информация об ошибке. |
| message | string |  | Описание ошибки. |
