---
spec: seller
path: /v1/product/certificate/unbind
method: POST
operation_id: CertificateUnbind
tags: [CertificationAPI]
deprecated: false
---

# POST /v1/product/certificate/unbind

**operationId:** `CertificateUnbind`  
**Теги:** CertificationAPI  
**Статус:** актуален

**Отвязать товар от сертификата**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ProductCertificateUnbindRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| certificate_id | integer (int32) | да | Идентификатор сертификата. |
| product_id | array<string> |  | Список идентификаторов товара в системе Ozon — `product_id`, которые нужно отвязать от сертификата. |
| skus | array<string> |  | Список идентификаторов товаров в системе Ozon — SKU, которые нужно отвязать от сертификата. |

## Ответы

### 200 — Товар отвязан от сертификата

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<ProductCertificateUnbindResponseItem> |  | Результат работы метода. |
| result[].error | string |  | Сообщение об ошибке при отвязывании товара. |
| result[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| result[].updated | boolean |  | Был ли отвязан товар от сертификата: - `true` — отвязан, - `false` — не отвязан. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
