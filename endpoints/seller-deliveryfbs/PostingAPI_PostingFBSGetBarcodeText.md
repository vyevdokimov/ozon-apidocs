---
spec: seller
path: /v2/posting/fbs/act/get-barcode/text
method: POST
operation_id: PostingAPI_PostingFBSGetBarcodeText
tags: [DeliveryFBS]
deprecated: false
---

# POST /v2/posting/fbs/act/get-barcode/text

**operationId:** `PostingAPI_PostingFBSGetBarcodeText`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Значение штрихкода для отгрузки отправления**

Используйте этот метод, чтобы получить штрихкод из ответа [/v2/posting/fbs/act/get-barcode](#operation/PostingAPI_PostingFBSGetBarcode) в текстовом виде.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2PostingFBSGetBarcodeRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| id | integer (int64) | да | Идентификатор перевозки. |

## Ответы

### 200 — Значение штрихкода

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | string |  | Штрихкод в текстовом виде. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
