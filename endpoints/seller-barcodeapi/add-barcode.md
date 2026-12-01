---
spec: seller
path: /v1/barcode/add
method: POST
operation_id: add-barcode
tags: [BarcodeAPI]
deprecated: false
---

# POST /v1/barcode/add

**operationId:** `add-barcode`  
**Теги:** BarcodeAPI  
**Статус:** актуален

**Привязать штрихкод к товару**

Если у товара есть штрихкод, который не указан в системе Ozon, привяжите его с помощью этого метода. Чтобы сгенерировать штрихкод, используйте метод [/v1/barcode/generate]( #operation/generate-barcode). [Подробнее о требованиях к штрихкодам в Базе знаний продавца](https://seller-edu.ozon.ru/libra/work-with-goods/trebovaniya-k-kartochkam-tovarov/product-information/rabota-so-shtrihkodami#какие-требования-у-штрихкодов) На одном товаре может быть до 100 штрихкодов. С одного аккаунта продавца можно использовать метод не больше 20 раз в минуту.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1AddBarcodeRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| barcodes | array<v1Barcode> | да | Список штрихкодов и товаров. |
| barcodes[].barcode | string | да | Значение штрихкода. Не больше 100 символов. |
| barcodes[].sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |

## Ответы

### 200 — Штрихкод привязан

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors | array<v1AddBarcodeResult> |  | Список ошибок. |
| errors[].code | string |  | Код ошибки. |
| errors[].error | string |  | Описание ошибки. |
| errors[].barcode | string |  | Штрихкод, который не удалось привязать. |
| errors[].sku | integer (int64) |  | Идентификатор товара, к которому не удалось привязать штрихкод. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
