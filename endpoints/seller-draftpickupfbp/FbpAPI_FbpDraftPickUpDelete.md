---
spec: seller
path: /v1/fbp/draft/pick-up/delete
method: POST
operation_id: FbpAPI_FbpDraftPickUpDelete
tags: [DraftPickupFBP]
deprecated: false
---

# POST /v1/fbp/draft/pick-up/delete

**operationId:** `FbpAPI_FbpDraftPickUpDelete`  
**Теги:** DraftPickupFBP  
**Статус:** актуален

**Отменить черновик заявки на pick-up поставку**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpDraftPickUpDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_id | string | да | Идентификатор поставки. |

## Ответы

### 200 — Черновик отменён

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
