---
spec: seller
path: /v1/posting/unpaid-legal/product/list
method: POST
operation_id: PostingAPI_UnpaidLegalProductList
tags: [FBS]
deprecated: false
---

# POST /v1/posting/unpaid-legal/product/list

**operationId:** `PostingAPI_UnpaidLegalProductList`  
**Теги:** FBS  
**Статус:** актуален

**Список неоплаченных товаров, заказанных юридическими лицами**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1PostingUnpaidLegalProductListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| limit | integer (int32) | да | Количество значений в ответе. |

## Ответы

### 200 — Список неоплаченных товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| products | array<v1PostingUnpaidLegalProductListResponseProducts> |  | Список неоплаченных товаров. |
| products[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| products[].quantity | integer (int32) |  | Количество экземпляров. |
| products[].name | string |  | Название товара. |
| products[].image_url | string |  | Ссылка на изображение товара. |
| cursor | string |  | Указатель для выборки следующих данных. |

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
