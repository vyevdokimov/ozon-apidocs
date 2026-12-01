---
spec: seller
path: /v1/posting/marks
method: POST
operation_id: PostingAPI_PostingMarks
tags: [FboPostingAPI]
deprecated: false
---

# POST /v1/posting/marks

**operationId:** `PostingAPI_PostingMarks`  
**Теги:** FboPostingAPI  
**Статус:** актуален

**Получить маркировки экземпляров из отправления**

Возвращает статусы выдачи экземпляров и коды маркировки «Честный ЗНАК» для каждого отправления. Укажите в чеке и выведите из оборота маркировки экземпляров из параметра `issued_exemplars` в ответе.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1PostingMarksRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_numbers | array<string> |  | Идентификаторы отправлений. |

## Ответы

### 200 — Список экземпляров отправления с маркировками

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| invalid_postings | array<string> |  | Список неверных идентификаторов отправлений. |
| issued_exemplars | array<PostingMarksResponseIssuedExemplar> |  | Список выданных покупателям экземпляров товаров. |
| issued_exemplars[].exemplar_id | integer (int64) |  | Идентификатор экземпляра. |
| issued_exemplars[].mandatory_marks | array<string> |  | Cписок маркировок выданных покупателям экземпляров. |
| issued_exemplars[].posting_number | string |  | Идентификатор отправления. |
| issued_exemplars[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| non_issued_exemplars | array<PostingMarksResponseNonIssuedExemplar> |  | Список не выданных покупателям экземпляров товаров. |
| non_issued_exemplars[].exemplar_id | integer (int64) |  | Идентификатор экземпляра. |
| non_issued_exemplars[].posting_number | string |  | Идентификатор отправления. |
| non_issued_exemplars[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
