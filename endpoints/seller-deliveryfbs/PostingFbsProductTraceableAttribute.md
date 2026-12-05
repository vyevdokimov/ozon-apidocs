---
spec: seller
path: /v1/posting/fbs/product/traceable/attribute
method: POST
operation_id: PostingFbsProductTraceableAttribute
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/posting/fbs/product/traceable/attribute

**operationId:** `PostingFbsProductTraceableAttribute`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Получить список незаполненных атрибутов для прослеживаемых товаров**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1PostingFbsProductTraceableAttributeRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления. |

## Ответы

### 200 — Список незаполненных атрибутов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| products | array<v1PostingFbsProductTraceableAttributeResponseProduct> |  | Список товаров в отправлении. |
| products[].required_attributes | array<string> |  | Обязательные атрибуты. |
| products[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
