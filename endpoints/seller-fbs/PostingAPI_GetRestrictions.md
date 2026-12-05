---
spec: seller
path: /v1/posting/fbs/restrictions
method: POST
operation_id: PostingAPI_GetRestrictions
tags: [FBS]
deprecated: false
---

# POST /v1/posting/fbs/restrictions

**operationId:** `PostingAPI_GetRestrictions`  
**Теги:** FBS  
**Статус:** актуален

**Получить ограничения пункта приёма**

Метод для получения габаритных, весовых и прочих ограничений пункта приёма по номеру отправления. Метод применим только для работы по схеме FBS.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetRestrictionsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления, для которого нужно определить ограничения. |

## Ответы

### 200 — Ограничения пункта приёма

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.posting_number | string |  | Номер отправления. |
| result.max_posting_weight | number (double) |  | Ограничение по максимальному весу в граммах. |
| result.min_posting_weight | number (double) |  | Ограничение по минимальному весу в граммах. |
| result.width | number (double) |  | Ограничение по ширине в сантиметрах. |
| result.length | number (double) |  | Ограничение по длине в сантиметрах. |
| result.height | number (double) |  | Ограничение по высоте в сантиметрах. |
| result.max_posting_price | number (double) |  | Ограничение по максимальной стоимости отправления в рублях. |
| result.min_posting_price | number (double) |  | Ограничение по минимальной стоимости отправления в рублях. |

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
