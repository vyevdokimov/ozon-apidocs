---
spec: seller
path: /v1/carriage/pass/delete
method: POST
operation_id: carriagePassDelete
tags: [Pass]
deprecated: false
---

# POST /v1/carriage/pass/delete

**operationId:** `carriagePassDelete`  
**Теги:** Pass  
**Статус:** актуален

**Удалить пропуск**

## Параметры

Параметров нет.

## Тело запроса

Схема: `sellerSellerAPIArrivalPassDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| arrival_pass_ids | array<string> | да | Идентификаторы пропусков. |
| carriage_id | integer (int64) | да | Идентификатор перевозки. |

## Ответы

### 200 — Пропуск удалён


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
