---
spec: seller
path: /v2/products/delete
method: POST
operation_id: ProductAPI_DeleteProducts
tags: [ProductAPI]
deprecated: false
---

# POST /v2/products/delete

**operationId:** `ProductAPI_DeleteProducts`  
**Теги:** ProductAPI  
**Статус:** актуален

**Удалить товар без SKU из архива**

В одном запросе можно передать до 500 идентификаторов.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `productv2DeleteProductsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| products | array<DeleteProductsRequestProduct> | да | Идентификатор товара в системе Ozon — `product_id`. |
| products[].offer_id | string | да | Идентификатор товара в системе продавца — артикул. |

## Ответы

### 200 — Товар удалён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| status | array<DeleteProductsResponseDeleteStatus> |  | Статус обработки запроса. |
| status[].error | string |  | Причина ошибки, которая возникла при обработке запроса. |
| status[].is_deleted | boolean |  | Если запрос выполнен без ошибок и товары удалены — `true`. |
| status[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |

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
