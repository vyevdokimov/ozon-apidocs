---
spec: seller
path: /v5/product/info/prices
method: POST
operation_id: ProductAPI_GetProductInfoPrices
tags: [Prices&StocksAPI]
deprecated: false
---

# POST /v5/product/info/prices

**operationId:** `ProductAPI_GetProductInfoPrices`  
**Теги:** Prices&StocksAPI  
**Статус:** актуален

**Получить информацию о цене товара**

7 декабря 2026 года отключим параметр total в ответе метода. Переключитесь на total_items . Вы можете посмотреть историю обновления цен только в личном кабинете продавца. Подробнее об истории обновления цен в Базе знаний продавца

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `productv5GetProductInfoPricesV5Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.offer_id | array<string> |  | Фильтр по параметру `offer_id`. Можно передавать до 1000 значений. |
| filter.price_index_country | object (product.v5.Filter.PriceIndexCountry.Enum) |  |  |
| filter.product_id | array<string> |  | Фильтр по параметру `product_id`. Можно передавать до 1000 значений. |
| filter.visibility | object (productv5GetProductListRequestFilterFilterVisibility) |  |  |
| limit | integer (int32) | да | Количество значений на странице. |

## Ответы

### 200 — Информация о цене товара

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| items | array<productGetProductInfoPricesV5ResponseItem> |  | Список товаров. |
| total | integer (int32) |  | Количество товаров в списке. |
| total_items | integer (int64) |  | Количество товаров в списке. |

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
