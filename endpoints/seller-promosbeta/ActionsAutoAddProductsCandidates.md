---
spec: seller
path: /v1/actions/auto-add/products/candidates
method: POST
operation_id: ActionsAutoAddProductsCandidates
tags: [PromosBeta]
deprecated: true
---

# POST /v1/actions/auto-add/products/candidates

**operationId:** `ActionsAutoAddProductsCandidates`  
**Теги:** PromosBeta  
**Статус:** устарел (deprecated)

**Получить список доступных товаров для автодобавления в акцию**

13 октября 2026 года отключим метод. Переключитесь на /v2/actions/auto-add/products/candidates . Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2009-Novye-metody-dlia-upravleniia-avtodobavleniem-tovarov-v-aktsii/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `actions.v1.ActionsAutoAddProductsCandidatesRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | integer (uint64) | да | Идентификатор акции. |
| auto_add_date | string (date-time) | да | Дата и время автодобавления товаров в акцию из параметра `result.auto_add_dates` в ответе метода [/v1/actions](#operation/Promos). |
| limit | integer (uint64) | да | Количество значений в ответе. |
| offset | integer (uint64) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, ответ начнётся с 11-го найденного элемента. |

## Ответы

### 200 — Список доступных товаров для автодобавления в акцию

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| products | array<actions.v1.ActionsAutoAddProductsCandidatesResponse.Products> |  | Список доступных товаров для автодобавления. |
| products[].action_price_to_auto_add | number (double) |  | Цена товара по акции. |
| products[].base_price | number (double) |  | Цена товара до скидки. |
| products[].currency | string |  | Валюта цен. |
| products[].marketplace_seller_price | number (double) |  | Цена товара с учётом акций, кроме акций за счёт Ozon. |
| products[].max_discount_price | number (double) |  | Максимальная цена товара для автодобавления в акцию. |
| products[].min_action_quantity | integer (uint64) |  | Минимальное число единиц товара в акции типа «Скидка на сток». |
| products[].min_seller_price | number (double) |  | Минимальная цена товара после применения акций. |
| products[].name | string |  | Название товара. |
| products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| products[].price | number (double) |  | Цена товара без скидки. |
| products[].product_id | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| products[].quantity_to_auto_add | integer (uint64) |  | Количество товара в акции. |
| products[].sku | integer (uint64) |  | Идентификатор товара в системе Ozon — SKU. |
| total | integer (uint64) |  | Количество товаров. |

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
