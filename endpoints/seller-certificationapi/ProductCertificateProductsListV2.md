---
spec: seller
path: /v2/product/certificate/products/list
method: POST
operation_id: ProductCertificateProductsListV2
tags: [CertificationAPI]
deprecated: false
---

# POST /v2/product/certificate/products/list

**operationId:** `ProductCertificateProductsListV2`  
**Теги:** CertificationAPI  
**Статус:** актуален

**Получить список товаров, которые привязаны к сертификату**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `certification.v2.ProductCertificateProductsListV2Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| certificate_id | integer (int32) | да | Идентификатор сертификата. Получите методом [/v1/product/certificate/list](#operation/CertificateList). |
| filter.status | string |  | Статус проверки товара при привязке к сертификату: - `awaiting_verification` — ожидает проверки; - `approved` — проверка пройдена; - `declined` — проверка не пройдена; - `background_check` — на проверке. |
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. При первом запросе оставьте это поле пустым. Чтобы получить следующие значения, укажите последнее значение `products.sku` из ответа предыдущего запроса. |
| limit | integer (int64) | да | Количество значений в ответе. |

## Ответы

### 200 — Список товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| products | array<certification.v2.ProductCertificateProductsListV2Response.Product> |  | Товары, которые привязаны к сертификату. |
| products[].image | string |  | Изображение товара. |
| products[].name | string |  | Название товара. |
| products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| products[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| products[].status | string |  | Статус проверки товара при привязке к сертификату: - `awaiting_verification` — ожидает проверки; - `approved` — проверка пройдена; - `declined` — проверка не пройдена; - `background_check` — на проверке. |
| total | integer (int64) |  | Общее количество товаров, которые привязаны к сертификату. |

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
