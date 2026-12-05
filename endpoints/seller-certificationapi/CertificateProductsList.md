---
spec: seller
path: /v1/product/certificate/products/list
method: POST
operation_id: CertificateProductsList
tags: [CertificationAPI]
deprecated: true
---

# POST /v1/product/certificate/products/list

**operationId:** `CertificateProductsList`  
**Теги:** CertificationAPI  
**Статус:** устарел (deprecated)

**Список товаров, привязанных к сертификату**

12 декабря 2026 года отключим метод. Переключитесь на /v2/product/certificate/products/list .

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ProductCertificateProductsListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| certificate_id | integer (int32) | да | Идентификатор сертификата. |
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. При первом запросе оставьте это поле пустым. Чтобы получить следующие значения, укажите последнее значение `result.items.product_id` из ответа предыдущего запроса. |
| limit | integer (int64) |  | Количество значений на странице. |
| product_status_code | string |  | Статус проверки товара при привязке к сертификату. |
| page | integer (int32) |  | Номер страницы, с которой выводить список. Минимальное значение — 1. |
| page_size | integer (int32) |  | Количество объектов на странице. |

## Ответы

### 200 — Список товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.items | array<ProductCertificateProductsListResponseProduct> |  | Список товаров. |
| result.items[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| result.items[].product_status_code | string |  | Статус обработки товара при привязке к сертификату. |
| result.items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| result.count | integer (int64) |  | Количество найденных товаров. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
