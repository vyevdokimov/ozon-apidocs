---
spec: seller
path: /v1/review/first-reviews-collection/product/list
method: POST
operation_id: ReviewFirstReviewsCollectionProductList
tags: [ReviewAPIBeta]
deprecated: false
---

# POST /v1/review/first-reviews-collection/product/list

**operationId:** `ReviewFirstReviewsCollectionProductList`  
**Теги:** ReviewAPIBeta  
**Статус:** актуален

**Получить список товаров, которые участвуют в сборе отзывов**

Вы можете оставить обратную связь по этому методу в [комментариях](https://dev.ozon.ru/community/2405-Novaia-gruppa-metodov-po-rabote-s-kampaniei-Sbor-pervykh-otzyvov/) к обсуждению в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `review.v1.ReviewFirstReviewsCollectionProductListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| limit | integer (int32) |  | Количество товаров в ответе. |
| offset | integer (int32) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. |

## Ответы

### 200 — Список товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_excluded_categories | boolean |  | `true`, если у продавца есть товары в исключённых категориях. Такие товары не возвращаются в ответе. |
| has_next | boolean |  | `true`, если в ответе вернули не все товары. |
| is_only_excluded_categories | boolean |  | `true`, если все товары продавца в исключённых категориях. |
| items | array<review.v1.ReviewFirstReviewsCollectionProductListResponse.Items> |  | Информация о товарах. |
| items[].activation_at | string (date-time) |  | Дата и время активации товара. |
| items[].in_promotion | boolean |  | `true`, если товар участвует в сборе отзывов. |
| items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |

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
