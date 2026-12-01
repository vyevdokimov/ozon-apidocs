---
spec: seller
path: /v1/posting/cancel/status
method: POST
operation_id: PostingAPI_PostingCancelStatus
tags: [FboPostingAPI]
deprecated: false
---

# POST /v1/posting/cancel/status

**operationId:** `PostingAPI_PostingCancelStatus`  
**Теги:** FboPostingAPI  
**Статус:** актуален

**Проверить статус отмены отправления**

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1PostingCancelStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string |  | Идентификатор отправления. |

## Ответы

### 200 — Статус отмены отправления

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_number | string |  | Номер заказа. |
| posting_number | array<string> |  | Идентификатор отправления. |
| state | string |  | Статус отмены отправления: - `Подтверждена`, - `На подтверждении`, - `Отклонена`, - `Ожидает обработки`. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
