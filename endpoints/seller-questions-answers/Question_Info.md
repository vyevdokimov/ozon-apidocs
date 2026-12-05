---
spec: seller
path: /v1/question/info
method: POST
operation_id: Question_Info
tags: [Questions&Answers]
deprecated: false
---

# POST /v1/question/info

**operationId:** `Question_Info`  
**Теги:** Questions&Answers  
**Статус:** актуален

**Информация о вопросе**

Доступно для продавцов с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1QuestionInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| question_id | string | да | Идентификатор вопроса. |

## Ответы

### 200 — Информация о вопросе

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| answers_count | integer (int64) |  | Количество ответов на вопрос. |
| author_name | string |  | Автор вопроса. |
| id | string |  | Идентификатор вопроса. |
| product_url | string |  | Ссылка на товар. |
| published_at | timestamp |  | Дата публикации вопроса. |
| question_link | string |  | Ссылка на вопрос. |
| sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| status | enum |  | Статус вопроса: - `NEW` — новый, - `ALL` — все вопросы, - `VIEWED` — просмотренный, - `PROCESSED` — обработанный, - `UNPROCESSED` — необработанный. |
| text | string |  | Текст вопроса. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | string |  | Дополнительная информация об ошибке. |
| message | string |  | Описание ошибки. |
