---
spec: seller
path: /v1/fbs/posting/product/exemplar/update
method: POST
operation_id: PostingAPI_FbsPostingProductExemplarUpdate
tags: [FBS&rFBSMarks]
deprecated: false
---

# POST /v1/fbs/posting/product/exemplar/update

**operationId:** `PostingAPI_FbsPostingProductExemplarUpdate`  
**Теги:** FBS&rFBSMarks  
**Статус:** актуален

**Обновить данные экземпляров**

Используйте метод после передачи информации по экземплярам методом [/v6/fbs/posting/product/exemplar/set](#operation/PostingAPI_FbsPostingProductExemplarSetV6), чтобы сохранить обновлённые данные по экземплярам для отправлений в статусе «Ожидает отгрузки».

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbsPostingProductExemplarUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления. |

## Ответы

### 200 — Данные обновлены


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
