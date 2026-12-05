---
spec: seller
path: /v1/posting/fbs/traceable/split
method: POST
operation_id: PostingFbsTraceableSplit
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/posting/fbs/traceable/split

**operationId:** `PostingFbsTraceableSplit`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Разделить отправление с прослеживаемыми товарами**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1PostingFbsTraceableSplitRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления. |

## Ответы

### 200 — Заказ разделён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| postings | array<v1PostingFbsTraceableSplitResponsePosting> |  | Информация об отправлениях. |
| postings[].posting_number | string |  | Номер отправления. |
| postings[].potential_blr_traceable | boolean |  | Признак, что товар потенциально прослеживаемый: - `true` — отправление считается прослеживаемым на данный момент. При сборке статус может измениться. - `false` — отправление не прослеживаемое на данный момент или его статус неизвестный. |
| postings[].products | array<PostingFbsTraceableSplitResponsePostingProduct> |  | Список товаров в отправлении. |
| postings[].products | array<PostingFbsTraceableSplitResponsePostingProduct> |  | Список товаров в отправлении. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
