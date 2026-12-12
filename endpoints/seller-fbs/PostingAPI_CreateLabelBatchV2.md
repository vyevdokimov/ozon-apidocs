---
spec: seller
path: /v2/posting/fbs/package-label/create
method: POST
operation_id: PostingAPI_CreateLabelBatchV2
tags: [FBS]
deprecated: true
---

# POST /v2/posting/fbs/package-label/create

**operationId:** `PostingAPI_CreateLabelBatchV2`  
**Теги:** FBS  
**Статус:** устарел (deprecated)

**Создать задание на формирование этикеток**

С 5 октября 2026 года метод возвращает новые этикетки для отправлений FBS. Подробнее о новых этикетках в Базе знаний продавца С 2 ноября 2026 года метод будет отключён. Переключитесь на /v3/posting/fbs/package-label/create . Если вы работаете по схеме rFBS или rFBS Express, изучите процесс печати этикетки в Базе знаний продавца . Метод для создания задания на асинхронное формирование этикеток для отправлений в статусе «Ожидает отгрузки» — `awaiting_deliver`. Метод может вернуть несколько заданий: на формирование маленькой и большой этикетки. Рекомендуем запрашивать этикетки через 45–60 секунд…

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1CreateLabelBatchRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | array<string> | да | Номера отправлений, для которых нужны этикетки. |

## Ответы

### 200 — Задания на формирование этикеток

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.tasks | array<v2CreateLabelBatchResponseResultTasks> |  | Список заданий. |
| result.tasks[].task_id | integer (int64) |  | Идентификатор задания на формирование этикеток. В зависимости от типа этикетки передайте значение в метод [/v1/posting/fbs/package-label/get](#operation/PostingAPI_GetLabelBatch). |
| result.tasks[].task_type | string |  | Тип задания на формирование этикеток: - `big_label` — для обычной этикетки, - `small_label` — для маленькой этикетки. |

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
