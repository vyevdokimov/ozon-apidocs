---
spec: seller
path: /v2/posting/fbs/product/cancel
method: POST
operation_id: PostingAPI_CancelFbsPostingProduct
tags: [FBS]
deprecated: false
---

# POST /v2/posting/fbs/product/cancel

**operationId:** `PostingAPI_CancelFbsPostingProduct`  
**Теги:** FBS  
**Статус:** актуален

**Отменить отправку некоторых товаров в отправлении**

Используйте метод, если вы не можете отправить часть продуктов из отправления. Чтобы получить идентификаторы причин отмены `cancel_reason_id` при работе по схемам FBS или rFBS, используйте метод [/v2/posting/fbs/cancel-reason/list](#operation/PostingAPI_GetPostingFbsCancelReasonList). Условно-доставленные отправления отменить нельзя.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `postingPostingProductCancelRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cancel_reason_id | integer (int64) | да | Идентификатор причины отмены отправления товара. |
| cancel_reason_message | string | да | Обязательное поле. Дополнительная информация по отмене. |
| items | array<PostingProductCancelRequestItem> | да | Информация о товарах. |
| items[].quantity | integer (int32) | да | Количество товара в отправлении. |
| items[].sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |
| posting_number | string | да | Идентификатор отправления. |

## Ответы

### 200 — Отправка отменена

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | string |  | Номер отправления. |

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
