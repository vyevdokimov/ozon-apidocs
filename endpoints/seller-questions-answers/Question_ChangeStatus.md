---
spec: seller
path: /v1/question/change-status
method: POST
operation_id: Question_ChangeStatus
tags: [Questions&Answers]
deprecated: false
---

# POST /v1/question/change-status

**operationId:** `Question_ChangeStatus`  
**Теги:** Questions&Answers  
**Статус:** актуален

**Изменить статус вопросов**

Доступно для продавцов с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1QuestionChangeStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| question_ids | array<string> | да | Идентификаторы вопросов. |
| status | string | да | Статусы вопросов: - `NEW` — новые, - `VIEWED` — просмотренные, - `PROCESSED` — обработанные. |

## Ответы

### 200 — Статус изменён


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | string |  | Дополнительная информация об ошибке. |
| message | string |  | Описание ошибки. |
