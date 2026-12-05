---
spec: seller
path: /v1/return/giveout/barcode-reset
method: POST
operation_id: ReturnAPI_GiveoutBarcodeReset
tags: [ReturnAPI]
deprecated: false
---

# POST /v1/return/giveout/barcode-reset

**operationId:** `ReturnAPI_GiveoutBarcodeReset`  
**Теги:** ReturnAPI  
**Статус:** актуален

**Сгенерировать новый штрихкод**

Используйте метод, если ваш штрихкод попал в посторонние руки. Метод возвращает PNG-файл с новым штрихкодом. После использования метода вы не сможете получить возвратную отгрузку по старым штрихкодам. Чтобы получить новый штрихкод в PDF-формате, запросите его методом [/v1/return/giveout/get-pdf](#operation/ReturnAPI_GiveoutGetPDF).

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

### 200 — Новый штрихкод

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| file_content | string |  | Изображение со штрихкодом в бинарном виде. |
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
