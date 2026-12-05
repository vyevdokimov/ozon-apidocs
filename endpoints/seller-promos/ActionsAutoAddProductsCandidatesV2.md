---
spec: seller
path: /v2/actions/auto-add/products/candidates
method: POST
operation_id: ActionsAutoAddProductsCandidatesV2
tags: [Promos]
deprecated: false
---

# POST /v2/actions/auto-add/products/candidates

**operationId:** `ActionsAutoAddProductsCandidatesV2`  
**Теги:** Promos  
**Статус:** актуален

**Получить список доступных товаров для автодобавления в акцию**

До 13 октября 2026 года метод работает аналогично /v1/actions/auto-add/products/candidates .

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `actions.v2.ActionsAutoAddProductsCandidatesRequest`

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
| products | array<actions.v2.ActionsAutoAddProductsCandidatesResponse.Products> |  | Список доступных товаров для автодобавления. |
| products[].action_price_to_auto_add.amount | string |  | Сумма. |
| products[].action_price_to_auto_add.currency | string |  | Валюта. |
| products[].base_price.amount | string |  | Сумма. |
| products[].base_price.currency | string |  | Валюта. |
| products[].currency | string |  | Валюта цен. |
| products[].has_expired_min_seller_price | boolean |  | `true`, если истёк срок действия ограничения для акции. |
| products[].id | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| products[].is_manually_added | boolean |  | `true`, если товар добавлен вручную. |
| products[].marketplace_seller_price.amount | string |  | Сумма. |
| products[].marketplace_seller_price.currency | string |  | Валюта. |
| products[].max_discount_price.amount | string |  | Сумма. |
| products[].max_discount_price.currency | string |  | Валюта. |
| products[].min_action_quantity | integer (uint64) |  | Минимальное число единиц товара в акции типа «Скидка на сток». |
| products[].min_seller_price.amount | string |  | Сумма. |
| products[].min_seller_price.currency | string |  | Валюта. |
| products[].name | string |  | Название товара. |
| products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| products[].price.amount | string |  | Сумма. |
| products[].price.currency | string |  | Валюта. |
| products[].quantity_to_auto_add | integer (uint64) |  | Количество товара в акции. |
| products[].sku | integer (uint64) |  | Идентификатор товара в системе Ozon — SKU. |
| products[].website_prices.price | object (money.MoneyWebsitePrices) |  |  |
| products[].website_prices.prices_by_schema | object |  | Цены товара по схемам доставки. |
| products[].will_be_quarantined | boolean |  | `true`, если товар попадает в карантин после автодобавления. |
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
