---
spec: seller
path: /v1/fbp/draft/drop-off/delete
method: POST
operation_id: FbpDraftDropOffDelete
tags: [DraftDropOffFBP]
deprecated: false
---

# POST /v1/fbp/draft/drop-off/delete

**operationId:** `FbpDraftDropOffDelete`  
**Теги:** DraftDropOffFBP  
**Статус:** актуален

**Удалить черновик для доставки в drop-off пункт**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpDraftDropOffDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_id | string | да | Идентификатор заявки на поставку. |

## Ответы

### 200 — Черновик удалён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cancellation_state.cancellation_error.error_code | object (CancellationErrorCode) |  |  |
| cancellation_state.cancellation_error.message | string |  | Описание ошибки. |
| cancellation_state.cancellation_status | object (v1CancellationStateStatus) |  |  |
| row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
