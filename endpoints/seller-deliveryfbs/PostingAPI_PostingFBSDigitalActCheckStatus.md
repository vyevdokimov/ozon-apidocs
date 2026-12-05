---
spec: seller
path: /v2/posting/fbs/digital/act/check-status
method: POST
operation_id: PostingAPI_PostingFBSDigitalActCheckStatus
tags: [DeliveryFBS]
deprecated: true
---

# POST /v2/posting/fbs/digital/act/check-status

**operationId:** `PostingAPI_PostingFBSDigitalActCheckStatus`  
**Теги:** DeliveryFBS  
**Статус:** устарел (deprecated)

**Статус формирования накладной**

Метод устаревает и будет отключён 22 марта 2026 года. Переключитесь на /v2/posting/fbs/act/check-status .

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2PostingFBSDigitalActCheckStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| id | integer (int64) | да | Номер задания на формирование документов (также идентификатор перевозки) из метода [POST /v2/posting/fbs/act/create](#operation/PostingAPI_PostingFBSActCreate). |

## Ответы

### 200 — Статус формирования накладной

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| id | integer (int64) |  | Номер задания на формирование документов. |
| status | string |  | Cтатус формирования документов: - `FORMING` — ещё не готовы, - `FORMED` — сформированы успешно, - `CONFIRMED` — подписаны Ozon, - `CONFIRMED_WITH_MISMATCH` — подписаны Ozon с расхождениями, - `NOT_FOUND` — документы не найдены, - `UNKNOWN_ERROR` — произошла ошибка. |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
