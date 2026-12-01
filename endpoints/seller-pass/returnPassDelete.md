---
spec: seller
path: /v1/return/pass/delete
method: POST
operation_id: returnPassDelete
tags: [Pass]
deprecated: false
---

# POST /v1/return/pass/delete

**operationId:** `returnPassDelete`  
**Теги:** Pass  
**Статус:** актуален

**Удалить пропуск для возврата**

## Параметры

Параметров нет.

## Тело запроса

Схема: `arrivalpassArrivalPassDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| arrival_pass_ids | array<string> | да | Идентификаторы пропусков. |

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
