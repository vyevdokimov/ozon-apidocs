---
spec: seller
path: /v1/posting/fbs/package-label/get
method: POST
operation_id: PostingAPI_GetLabelBatch
tags: [FBS]
deprecated: true
---

# POST /v1/posting/fbs/package-label/get

**operationId:** `PostingAPI_GetLabelBatch`  
**Теги:** FBS  
**Статус:** устарел (deprecated)

**Получить файл с этикетками**

C 5 октября 2026 года метод возвращает новые этикетки для отправлений FBS. Подробнее о новых этикетках в Базе знаний продавца С 2 ноября 2026 года метод будет отключён. Переключитесь на /v2/posting/fbs/package-label/get . Метод для получения этикеток после вызова [/v1/posting/fbs/package-label/create](#operation/PostingAPI_CreateLabelBatch).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetLabelBatchRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| task_id | integer (int64) | да | Номер задания на формирование этикеток из ответа метода [/v1/posting/fbs/package-label/create](#operation/PostingAPI_CreateLabelBatch). |

## Ответы

### 200 — Статус формирования этикеток или файл с ними

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.error | string |  | Код ошибки. |
| result.file_url | string |  | Ссылка на файл с этикетками. |
| result.printed_postings_count | integer (int32) |  | Количество напечатанных этикеток. |
| result.status | string |  | Статус формирования этикеток: - `pending` — задание в очереди. - `in_progress` — формируются. - `completed` — файл с этикетками готов. - `error` — ошибка при создании файла. |
| result.unprinted_postings | array<ResultUnprintedPosting> |  | Информация об ошибках, из-за которых не получилось напечатать этикетки. |
| result.unprinted_postings[].msg | string |  | Причина ошибки. |
| result.unprinted_postings[].posting_number | string |  | Номер отправления. |
| result.unprinted_postings_count | integer (int32) |  | Количество этикеток, которые не получилось напечатать. |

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
