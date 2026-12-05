---
spec: seller
path: /v2/posting/fbs/package-label/get
method: POST
operation_id: PostingFbsPackageLabelGet
tags: [FBS]
deprecated: false
---

# POST /v2/posting/fbs/package-label/get

**operationId:** `PostingFbsPackageLabelGet`  
**Теги:** FBS  
**Статус:** актуален

**Получить файл с этикетками**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `posting.v2.PostingFbsPackageLabelGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| task_id | integer (int64) | да | Идентификатор задания из ответа метода [/v3/posting/fbs/package-label/create](#operation/PostingFbsPackageLabelCreate). |

## Ответы

### 200 — Статус формирования этикеток или файл с ними

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error.code | string |  | Код ошибки. |
| error.message | string |  | Описание ошибки. |
| file_url | string |  | Ссылка на файл с этикетками. |
| status.code | string |  | Статус формирования этикеток: - `pending` — задание в очереди; - `in_progress` — формируются; - `completed` — файл с этикетками готов; - `error` — ошибка при создании файла. |
| status.postings_count | integer (int32) |  | Количество отправлений, по которым запрашивались этикетки. |
| status.printed_postings_count | integer (int32) |  | Количество отправлений, по которым получилось сгенерировать этикетки. |
| status.unprinted_postings | array<posting.v2.PostingFbsPackageLabelGetResponse.Status.UnprintedPostings> |  | Информация об ошибках, из-за которых не получилось сгенерировать этикетки. |
| status.unprinted_postings[].message | string |  | Описание ошибки. |
| status.unprinted_postings[].posting_number | string |  | Номер отправления. |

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
