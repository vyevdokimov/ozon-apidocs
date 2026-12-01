---
spec: seller
path: /v1/barcode/generate
method: POST
operation_id: generate-barcode
tags: [BarcodeAPI]
deprecated: false
---

# POST /v1/barcode/generate

**operationId:** `generate-barcode`  
**Теги:** BarcodeAPI  
**Статус:** актуален

**Создать штрихкод для товара**

Если у товара нет штрихкода, вы можете создать его с помощью этого метода. Если штрихкод уже есть, но он не указан в системе Ozon, вы можете привязать его через метод [/v1/barcode/add](#operation/add-barcode). За один запрос вы можете создать штрихкоды не больше чем для 100 товаров. С одного аккаунта продавца можно использовать метод не больше 20 раз в минуту.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1GenerateBarcodeRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| product_ids | array<string> | да | Идентификаторы товаров, для которых нужно создать штрихкод. |

## Ответы

### 200 — Штрихкод создан

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors | array<v1GenerateBarcodeResult> |  | Ошибки при создании штрихкода. |
| errors[].code | string |  | Код ошибки. |
| errors[].error | string |  | Описание ошибки. |
| errors[].barcode | string |  | Штрихкод, при создании которого произошла ошибка. |
| errors[].product_id | integer (int64) |  | Идентификатор товара, для которого не удалось создать штрихкод. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
