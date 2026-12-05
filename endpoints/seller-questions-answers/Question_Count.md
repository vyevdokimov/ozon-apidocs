---
spec: seller
path: /v1/question/count
method: POST
operation_id: Question_Count
tags: [Questions&Answers]
deprecated: false
---

# POST /v1/question/count

**operationId:** `Question_Count`  
**Теги:** Questions&Answers  
**Статус:** актуален

**Количество вопросов по статусам**

Доступно для продавцов с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Количество вопросов по статусам

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| all | integer (int64) |  | Всего вопросов. |
| new | integer (int64) |  | Новые вопросы. |
| processed | integer (int64) |  | Обработанные вопросы. |
| unprocessed | integer (int64) |  | Необработанные вопросы. |
| viewed | integer (int64) |  | Просмотренные вопросы. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | string |  | Дополнительная информация об ошибке. |
| message | string |  | Описание ошибки. |
