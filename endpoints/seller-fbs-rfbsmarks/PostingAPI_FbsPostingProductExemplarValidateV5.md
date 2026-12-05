---
spec: seller
path: /v5/fbs/posting/product/exemplar/validate
method: POST
operation_id: PostingAPI_FbsPostingProductExemplarValidateV5
tags: [FBS&rFBSMarks]
deprecated: false
---

# POST /v5/fbs/posting/product/exemplar/validate

**operationId:** `PostingAPI_FbsPostingProductExemplarValidateV5`  
**Теги:** FBS&rFBSMarks  
**Статус:** актуален

**Валидация кодов маркировки**

Метод для проверки кодов на соответствие требованиям системы «Честный ЗНАК» по количеству и составу символов, а также других маркировок. Если у вас нет номера грузовой таможенной декларации (ГТД), вы можете его не указывать.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v5FbsPostingProductExemplarValidateV5Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления. |
| products | array<v5FbsPostingProductExemplarValidateV5RequestProduct> | да | Список товаров. |
| products[].exemplars | array<v5FbsPostingProductExemplarValidateV5RequestProductExemplar> | да | Информация об экземплярах. |
| products[].exemplars[].gtd | string |  | Номер грузовой таможенной декларации (ГТД). |
| products[].exemplars[].marks | array<v5FbsPostingProductExemplarValidateV5RequestProductExemplarMark> |  | Список контрольных идентификационных знаков (КИЗ) и других маркировок в одном экземпляре. |
| products[].exemplars[].rnpt | string |  | Регистрационный номер партии товара (РНПТ). |
| products[].exemplars[].weight | number (float) |  | Фактический вес экземпляра. |
| products[].product_id | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |

## Ответы

### 200 — Результат валидации

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| products | array<v5FbsPostingProductExemplarValidateV5ResponseProduct> |  | Список товаров. |
| products[].error | string |  | Код ошибки. |
| products[].exemplars | array<v5FbsPostingProductExemplarValidateV5ResponseProductExemplar> |  | Информация об экземплярах. |
| products[].exemplars | array<v5FbsPostingProductExemplarValidateV5ResponseProductExemplar> |  | Информация об экземплярах. |
| products[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| products[].valid | boolean |  | Результат прохождения проверки. `true`, если коды всех экземпляров соответствуют требованиям. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
