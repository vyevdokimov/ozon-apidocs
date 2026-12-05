---
spec: seller
path: /v2/fbs/posting/last-mile
method: POST
operation_id: PostingAPI_FbsPostingLastMile
tags: [DeliveryrFBS]
deprecated: false
---

# POST /v2/fbs/posting/last-mile

**operationId:** `PostingAPI_FbsPostingLastMile`  
**Теги:** DeliveryrFBS  
**Статус:** актуален

**Изменить статус на «Последняя миля»**

Перед изменением статуса проверьте текущий статус отправления методом /v3/posting/fbs/get . Изменение статуса происходит асинхронно. Перевести отправление в статус «Последняя миля», если используется сторонняя служба доставки.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `postingFbsPostingLastMileRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | array<string> | да | Идентификатор отправления. |

## Ответы

### 200 — Статус изменён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<FbsPostingMoveStatusResponseMoveStatus> |  | Результат работы метода. |
| result[].error | string |  | Ошибка при обработке запроса. |
| result[].posting_number | string |  | Номер отправления. |
| result[].result | boolean |  | Если запрос выполнен без ошибок — `true`. |

### 400 — Invalid parameter

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Access denied

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Response not found

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Request conflict

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Internal server error

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
