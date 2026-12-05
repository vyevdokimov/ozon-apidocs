---
spec: seller
path: /v2/posting/fbs/get-by-barcode
method: POST
operation_id: PostingAPI_GetFbsPostingByBarcode
tags: [FBS]
deprecated: false
---

# POST /v2/posting/fbs/get-by-barcode

**operationId:** `PostingAPI_GetFbsPostingByBarcode`  
**Теги:** FBS  
**Статус:** актуален

**Получить информацию об отправлении по штрихкоду**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `postingGetFbsPostingByBarcodeRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| barcode | string | да | Штрихкод отправления или номер пломбы товара. Получите штрихкод отправления с помощью методов [/v3/posting/fbs/get](#operation/PostingAPI_GetFbsPostingV3), [/v4/posting/fbs/list](#operation/PostingFbsList) и [/v4/posting/fbs/unfulfilled/list](#operation/PostingFbsUnfulfilledList) в массиве `barcodes` или параметре `scanit`. |

## Ответы

### 200 — Информация об отправлении

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.barcodes.lower_barcode | string |  | Нижний штрихкод на маркировке отправления. |
| result.barcodes.upper_barcode | string |  | Верхний штрихкод на маркировке отправления. |
| result.cancel_reason_id | integer (int64) |  | Идентификатор причины отмены отправления. |
| result.created_at | string (date-time) |  | Дата и время создания отправления. |
| result.in_process_at | string (date-time) |  | Дата и время начала обработки отправления. |
| result.order_id | integer (int64) |  | Идентификатор заказа, к которому относится отправление. |
| result.order_number | string |  | Номер заказа, к которому относится отправление. |
| result.posting_number | string |  | Номер отправления. |
| result.products | array<v2FbsPostingProduct> |  | Список товаров в отправлении. |
| result.products[].exemplars | array<posting.v2.FbsPostingProduct.Exemplar> |  | Список экземпляров товара. |
| result.products[].name | string |  | Название товара. |
| result.products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| result.products[].price | string |  | Цена товара. |
| result.products[].quantity | integer (int64) |  | Количество товара в отправлении. |
| result.products[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| result.shipment_date | string (date-time) |  | Дата и время, до которой необходимо собрать отправление. Если отправление не собрать к этой дате — оно автоматически отменится. |
| result.status | string |  | Статус отправления. |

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
