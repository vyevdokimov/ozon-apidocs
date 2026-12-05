---
spec: seller
path: /v1/review/first-reviews-collection/product/toggle
method: POST
operation_id: ReviewFirstReviewsCollectionProductToggle
tags: [ReviewAPIBeta]
deprecated: false
---

# POST /v1/review/first-reviews-collection/product/toggle

**operationId:** `ReviewFirstReviewsCollectionProductToggle`  
**Теги:** ReviewAPIBeta  
**Статус:** актуален

**Остановить или продолжить сбор отзывов**

Вы можете оставить обратную связь по этому методу в [комментариях](https://dev.ozon.ru/community/2405-Novaia-gruppa-metodov-po-rabote-s-kampaniei-Sbor-pervykh-otzyvov/) к обсуждению в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `review.v1.ReviewFirstReviewsCollectionProductToggleRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<string> | да | Идентификаторы товаров в системе Ozon — SKU. |
| toggle | object (review.v1.ReviewFirstReviewsCollectionProductToggleRequest.Toggle.Enum) | да |  |

## Ответы

### 200 — Сбор отзывов остановлен или продолжен

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| sku_validation_error.skus | array<string> |  | Идентификаторы товаров в системе Ozon — SKU. |
| status | object (review.v1.ReviewFirstReviewsCollectionProductToggleResponse.Status.Enum) |  |  |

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
