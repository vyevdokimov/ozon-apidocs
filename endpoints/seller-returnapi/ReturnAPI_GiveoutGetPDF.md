---
spec: seller
path: /v1/return/giveout/get-pdf
method: POST
operation_id: ReturnAPI_GiveoutGetPDF
tags: [ReturnAPI]
deprecated: false
---

# POST /v1/return/giveout/get-pdf

**operationId:** `ReturnAPI_GiveoutGetPDF`  
**Теги:** ReturnAPI  
**Статус:** актуален

**Штрихкод для получения возвратной отгрузки в формате PDF**

Возвращает PDF-файл со штрихкодом. Метод работает только для схемы FBS.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1Empty`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| — | object |  |  |

## Ответы

### 200 — Штрихкод для возвратной отгрузки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| file_content | string |  | PDF-файл со штрихкодом в кодировке Base64. |
| file_name | string |  | Название файла. |
| content_type | string |  | Тип файла. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
