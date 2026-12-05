---
spec: seller
path: /v1/review/first-reviews-collection/product/list-detailed
method: POST
operation_id: ReviewFirstReviewsCollectionProductListDetailed
tags: [ReviewAPIBeta]
deprecated: false
---

# POST /v1/review/first-reviews-collection/product/list-detailed

**operationId:** `ReviewFirstReviewsCollectionProductListDetailed`  
**Теги:** ReviewAPIBeta  
**Статус:** актуален

**Получить информацию о товарах в сборе отзывов**

Вы можете оставить обратную связь по этому методу в [комментариях](https://dev.ozon.ru/community/2405-Novaia-gruppa-metodov-po-rabote-s-kampaniei-Sbor-pervykh-otzyvov/) к обсуждению в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `review.v1.ReviewFirstReviewsCollectionProductListDetailedRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. При первом запросе оставьте это поле пустым. Чтобы получить следующие значения, укажите `last_id` из ответа предыдущего запроса. |
| limit | integer (int32) |  | Количество значений на странице. |
| status | object (review.v1.ReviewFirstReviewsCollectionProductListDetailedRequest.Status.Enum) |  |  |

## Ответы

### 200 — Информация о товарах

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | `true`, если в ответе вернули не все товары. |
| items | array<review.v1.ReviewFirstReviewsCollectionProductListDetailedResponse.Items> |  | Информация о товарах. |
| items[].actions | array<review.v1.ReviewFirstReviewsCollectionProductListDetailedResponse.Items.Actions.Enum> |  | Доступные действия с товаром: - `UPDATE_TARGET` — изменить цель по отзывам; - `DELETE_ITEM` — удалить товар из сбора отзывов; - `CONTINUE_COLLECTING` — продолжить сбор отзывов; - `REPEAT_COLLECTING` — повторить сбор отзывов; - `STOP_COLLECTING` — остановить сбор отзывов. |
| items[].actions | array<review.v1.ReviewFirstReviewsCollectionProductListDetailedResponse.Items.Actions.Enum> |  | Доступные действия с товаром: - `UPDATE_TARGET` — изменить цель по отзывам; - `DELETE_ITEM` — удалить товар из сбора отзывов; - `CONTINUE_COLLECTING` — продолжить сбор отзывов; - `REPEAT_COLLECTING` — повторить сбор отзывов; - `STOP_COLLECTING` — остановить сбор отзывов. |
| items[].activated_count | integer (int64) |  | Количество собранных отзывов. |
| items[].activation_at | string (date-time) |  | Дата и время активации товара. |
| items[].is_available | boolean |  | `true`, если товар доступен. |
| items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| items[].status | object (review.v1.ReviewFirstReviewsCollectionProductListDetailedResponse.Items.Status.Enum) |  |  |
| items[].target | integer (int64) |  | Цель по отзывам для товара. |
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. Чтобы получить следующие значения, передайте полученное значение в следующем запросе в параметре `last_id`. |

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
