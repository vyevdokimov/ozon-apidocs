---
spec: seller
path: /v1/barcode/delete
method: POST
operation_id: BarcodeDelete
tags: [BarcodeAPI]
deprecated: false
---

# POST /v1/barcode/delete

**operationId:** `BarcodeDelete`  
**Теги:** BarcodeAPI  
**Статус:** актуален

**Отвязать штрихкод от товара**

Не получится отвязать штрихкод, если на складе есть остатки товара с таким штрихкодом или после продажи остатков прошло меньше 6 месяцев.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `barcode.v1.BarcodeDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| barcodes | array<barcode.v1.BarcodeDeleteRequest.Barcodes> | да | Список пар штрихкодов и товаров, которые нужно отвязать. |
| barcodes[].barcode | string | да | Значение штрихкода. |
| barcodes[].sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |

## Ответы

### 200 — Штрихкод отвязан от товара

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors | array<barcode.v1.BarcodeDeleteResponse.Errors> |  | Список ошибок. Если список пустой, все штрихкоды отвязаны успешно. |
| errors[].barcode | string |  | Штрихкод, который не удалось отвязать. |
| errors[].code | string |  | Код ошибки. |
| errors[].error | string |  | Описание ошибки. |
| errors[].sku | integer (int64) |  | Идентификатор товара, от которого не удалось отвязать штрихкод. |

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
