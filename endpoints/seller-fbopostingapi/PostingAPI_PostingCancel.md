---
spec: seller
path: /v1/posting/cancel
method: POST
operation_id: PostingAPI_PostingCancel
tags: [FboPostingAPI]
deprecated: false
---

# POST /v1/posting/cancel

**operationId:** `PostingAPI_PostingCancel`  
**Теги:** FboPostingAPI  
**Статус:** актуален

**Отменить отправление из заказа**

Отменяет отправление из заказа. Используйте идентификатор причины отмены `reasons.id` из метода [/v1/cancel-reason/list-by-posting](#operation/CancelReasonAPI_CancelReasonListByPosting).

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1PostingCancelRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления. |
| reason_id | integer (int32) | да | Идентификатор причины отмены. |
| reason_message | string |  | Дополнительная информация по отмене. |

## Ответы

### 200 — Сообщение со статусом отмены

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| message | string |  | Текст сообщения. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
