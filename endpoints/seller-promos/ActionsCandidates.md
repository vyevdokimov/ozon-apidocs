---
spec: seller
path: /v2/actions/candidates
method: POST
operation_id: ActionsCandidates
tags: [Promos]
deprecated: false
---

# POST /v2/actions/candidates

**operationId:** `ActionsCandidates`  
**Теги:** Promos  
**Статус:** актуален

**Получить список товаров, которые могут участвовать в акции**

До 13 октября 2026 года метод работает аналогично /v1/actions/candidates .

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `actions.v2.ActionsCandidatesRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | integer (uint64) |  | Идентификатор акции. Получите методом [/v1/actions](#operation/Promos). |
| last_id | string |  | Идентификатор последнего значения на странице. При первом запросе оставьте пустым. |
| limit | integer (uint64) |  | Количество значений на странице. |

## Ответы

### 200 — Список товаров, которые могут участвовать в акции

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| last_id | string |  | Идентификатор последнего значения на странице. Чтобы получить следующие значения, передайте полученное значение в следующем запросе в параметре `last_id`. |
| products | array<actions.v2.ActionsCandidatesResponse.Product> |  | Список товаров. |
| products[].action_price.amount | string |  | Сумма. |
| products[].action_price.currency | string |  | Валюта. |
| products[].alert_max_action_price.amount | string |  | Сумма. |
| products[].alert_max_action_price.currency | string |  | Валюта. |
| products[].alert_max_action_price_failed | boolean |  | `true`, если цена товара выше рекомендуемой. Товар может быть исключён из акции. |
| products[].current_boost | number (double) |  | Размер бустинга товара. |
| products[].id | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| products[].is_quarantined | boolean |  | `true`, если товар в карантине. |
| products[].marketplace_seller_price.amount | string |  | Сумма. |
| products[].marketplace_seller_price.currency | string |  | Валюта. |
| products[].max_action_price.amount | string |  | Сумма. |
| products[].max_action_price.currency | string |  | Валюта. |
| products[].max_boost | number (double) |  | Максимальный размер бустинга в процентах. |
| products[].min_boost | number (double) |  | Минимальный размер бустинга в процентах. |
| products[].min_seller_price.amount | string |  | Сумма. |
| products[].min_seller_price.currency | string |  | Валюта. |
| products[].min_stock | integer (uint64) |  | Минимальное число единиц товара в акции типа «Скидка на сток». |
| products[].price.amount | string |  | Сумма. |
| products[].price.currency | string |  | Валюта. |
| products[].price_max_elastic.amount | string |  | Сумма. |
| products[].price_max_elastic.currency | string |  | Валюта. |
| products[].price_min_elastic.amount | string |  | Сумма. |
| products[].price_min_elastic.currency | string |  | Валюта. |
| products[].recommended_stock | integer (uint64) |  | Рекомендуемое количество товара для участия в акции. |
| products[].website_prices.price | object (money.MoneyWebsitePrices) |  |  |
| products[].website_prices.prices_by_schema | object |  | Цены товара по схемам доставки. |
| total | integer (uint64) |  | Общее количество товаров, которое доступно для акции. |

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
