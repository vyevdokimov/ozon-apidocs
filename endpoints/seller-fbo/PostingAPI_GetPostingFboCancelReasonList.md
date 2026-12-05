---
spec: seller
path: /v1/posting/fbo/cancel-reason/list
method: POST
operation_id: PostingAPI_GetPostingFboCancelReasonList
tags: [FBO]
deprecated: false
---

# POST /v1/posting/fbo/cancel-reason/list

**operationId:** `PostingAPI_GetPostingFboCancelReasonList`  
**Теги:** FBO  
**Статус:** актуален

**Причины отмены отправлений по схеме FBO**

Возвращает список причин отмены для всех FBO-отправлений.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Причины отмены отправлений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| reasons | array<v1CancelReasonListByOrderResponseReasonFbo> |  | Информация о причинах отмены. |
| reasons[].id | integer (int64) |  | Идентификатор причины отмены. |
| reasons[].name | string |  | Причина отмены. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
