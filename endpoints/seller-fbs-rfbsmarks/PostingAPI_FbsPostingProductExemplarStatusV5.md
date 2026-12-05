---
spec: seller
path: /v5/fbs/posting/product/exemplar/status
method: POST
operation_id: PostingAPI_FbsPostingProductExemplarStatusV5
tags: [FBS&rFBSMarks]
deprecated: false
---

# POST /v5/fbs/posting/product/exemplar/status

**operationId:** `PostingAPI_FbsPostingProductExemplarStatusV5`  
**Теги:** FBS&rFBSMarks  
**Статус:** актуален

**Получить статус добавления экземпляров**

Метод для получения статусов добавления экземпляров, переданных в методе [/v6/fbs/posting/product/exemplar/set](#operation/PostingAPI_FbsPostingProductExemplarSetV6). Также возвращает данные по этим экземплярам.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v5FbsPostingProductExemplarStatusV5Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления. |

## Ответы

### 200 — Статусы проверки экземпляров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string |  | Номер отправления. |
| products | array<v5FbsPostingProductExemplarStatusV5ResponseProduct> |  | Список товаров. |
| products[].exemplars | array<v5FbsPostingProductExemplarStatusV5ResponseProductExemplar> |  | Информация об экземплярах. |
| products[].exemplars | array<v5FbsPostingProductExemplarStatusV5ResponseProductExemplar> |  | Информация об экземплярах. |
| products[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| products[].sealing_allowed | boolean |  | `true`, если товар можно опломбировать. |
| status | string |  | Статус проверки всех экземпляров и доступности сборки: - `ship_available` — сборка доступна; - `ship_not_available` — сборка недоступна; - `validation_in_process` — экземпляры на проверке; - `update_available` — редактирование информации об экземплярах доступно; - `update_not_available` — редактирование информации об экземплярах недоступно. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
