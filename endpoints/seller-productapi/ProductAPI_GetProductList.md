---
spec: seller
path: /v3/product/list
method: POST
operation_id: ProductAPI_GetProductList
tags: [ProductAPI]
deprecated: false
---

# POST /v3/product/list

**operationId:** `ProductAPI_GetProductList`  
**Теги:** ProductAPI  
**Статус:** актуален

**Список товаров**

7 декабря 2026 года отключим параметр result.total в ответе метода. Переключитесь на result.total_items . Метод для получения списка всех товаров. Если вы используете фильтр по идентификатору `offer_id` или `product_id`, остальные параметры заполнять не обязательно. Вернутся все товары с указанными идентификаторами, независимо от видимости. За один раз вы можете использовать только одну группу идентификаторов, не больше 1000 товаров. Если вы не используете для отображения идентификаторы, укажите `limit` и `last_id` в следующих запросах.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `productv3GetProductListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.offer_id | array<string> |  | Фильтр по параметру `offer_id`. Вы можете передавать список значений. |
| filter.product_id | array<string> |  | Фильтр по параметру `product_id`. Вы можете передавать список значений. |
| filter.skus | array<string> |  | Фильтр по параметру `sku`. Вы можете передавать список значений. |
| filter.visibility | object (productv3GetProductListRequestFilterFilterVisibility) |  |  |
| last_id | string |  | Идентификатор последнего значения на странице. При первом запросе оставьте это поле пустым. Чтобы получить следующие значения, укажите `last_id` из ответа предыдущего запроса. |
| limit | integer (int64) |  | Количество значений на странице. Минимум — 1, максимум — 1000. |

## Ответы

### 200 — Список товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.items | array<productv3GetProductListResponseItem> |  | Список товаров. |
| result.last_id | string |  | Идентификатор последнего значения на странице. Чтобы получить следующие значения, передайте полученное значение в следующем запросе в параметре `last_id`. |
| result.total | integer (int32) |  | Всего товаров. |
| result.total_items | integer (int64) |  | Всего товаров. |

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
