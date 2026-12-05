---
spec: seller
path: /v1/return/giveout/barcode
method: POST
operation_id: ReturnAPI_GiveoutGetBarcode
tags: [ReturnAPI]
deprecated: false
---

# POST /v1/return/giveout/barcode

**operationId:** `ReturnAPI_GiveoutGetBarcode`  
**Теги:** ReturnAPI  
**Статус:** актуален

**Значение штрихкода для возвратных отгрузок**

Используйте этот метод, чтобы получить штрихкод из ответа методов [/v1/return/giveout/get-png](#operation/ReturnAPI_GiveoutGetPNG) и [/v1/return/giveout/get-pdf](#operation/ReturnAPI_GiveoutGetPDF) в текстовом виде.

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

### 200 — Значение штрихкода

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| barcode | string |  | Значение штрихкода в текстовом виде. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
