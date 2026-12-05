---
spec: seller
path: /v1/question/top-sku
method: POST
operation_id: Question_TopSku
tags: [Questions&Answers]
deprecated: false
---

# POST /v1/question/top-sku

**operationId:** `Question_TopSku`  
**Теги:** Questions&Answers  
**Статус:** актуален

**Товары с наибольшим количеством вопросов**

Доступно для продавцов с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1QuestionTopSkuRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| limit | integer (int64) | да | Количество значений в ответе. |

## Ответы

### 200 — Идентификаторы товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| sku | array<string> |  | Список идентификаторов товаров в системе Ozon — SKU. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | string |  | Дополнительная информация об ошибке. |
| message | string |  | Описание ошибки. |
