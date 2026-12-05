---
spec: seller
path: /v1/question/list
method: POST
operation_id: Question_List
tags: [Questions&Answers]
deprecated: false
---

# POST /v1/question/list

**operationId:** `Question_List`  
**Теги:** Questions&Answers  
**Статус:** актуален

**Список вопросов**

Доступно для продавцов с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1QuestionListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.date_from | string (date-time) |  | Начало периода. |
| filter.date_to | string (date-time) |  | Конец периода. |
| filter.status | string |  | Статусы вопроса: - `NEW` — новый, - `ALL` — все вопросы, - `VIEWED` — просмотренный, - `PROCESSED` — обработанный, - `UNPROCESSED` — необработанный. |
| last_id | string |  | Идентификатор последнего значения на странице. Оставьте это поле пустым при выполнении первого запроса. Чтобы получить следующие значения, укажите `last_id` из ответа предыдущего запроса. |
| limit | integer (int64) |  | Количество значений в ответе. |
| sort_dir | object (question.v1.GetQuestionListRequest.SortDir.Enum) |  |  |

## Ответы

### 200 — Список вопросов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| questions | array<v1QuestionListResponseQuestions> |  | Вопросы. |
| last_id | string |  | Идентификатор последнего значения на странице. Чтобы получить следующие значения, передайте полученное значение в следующем запросе в параметре `last_id`. |
| has_next | boolean |  | `true`, если в ответе вернулись не все вопросы. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | string |  | Дополнительная информация об ошибке. |
| message | string |  | Описание ошибки. |
