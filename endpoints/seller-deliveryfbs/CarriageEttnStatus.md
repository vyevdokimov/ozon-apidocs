---
spec: seller
path: /v1/carriage/ettn/status
method: POST
operation_id: CarriageEttnStatus
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/carriage/ettn/status

**operationId:** `CarriageEttnStatus`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Получить статус проверки электронной ТТН на прослеживаемой перевозке FBS**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1CarriageEttnStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| carriage_id | integer (int64) | да | Идентификатор перевозки. |

## Ответы

### 200 — Статус проверки электронной ТТН

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors | array<string> |  | Ошибки проверки электронной ТТН на прослеживаемой отгрузке. |
| status | string |  | Статус проверки электронной ТТН на прослеживаемой отгрузке: - `NOT_UPLOADED` — не загружена; - `PROCESSING` — в процессе проверки; - `SUCCESS` — проверена; - `FAILED` — ошибка. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
