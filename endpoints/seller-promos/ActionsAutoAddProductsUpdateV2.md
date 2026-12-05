---
spec: seller
path: /v2/actions/auto-add/products/update
method: POST
operation_id: ActionsAutoAddProductsUpdateV2
tags: [Promos]
deprecated: false
---

# POST /v2/actions/auto-add/products/update

**operationId:** `ActionsAutoAddProductsUpdateV2`  
**Теги:** Promos  
**Статус:** актуален

**Добавить или обновить товары в автодобавлении в акцию**

До 13 октября 2026 года метод работает аналогично /v1/actions/auto-add/products/update , изменить цену на карточке товара с помощью метода не получится.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `actions.v2.ActionsAutoAddProductsUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | integer (uint64) | да | Идентификатор акции. |
| auto_add_date | string (date-time) | да | Дата и время автодобавления товаров в акцию из параметра `result.auto_add_dates` в ответе метода [/v1/actions](#operation/Promos). |
| products | array<actions.v2.ActionsAutoAddProductsUpdateRequest.ProductToActivate> | да | Список товаров, которые нужно добавить или обновить в автодобавлении. |
| products[].action_price.amount | string |  | Сумма. |
| products[].action_price.currency | string |  | Валюта. |
| products[].id | integer (uint64) |  | Идентификатор товара. |
| products[].stock | integer (uint64) |  | Количество единиц товара в акции для акции «Промокоды». Не указывайте для акций «Эластичный бустинг» и «Максимальный бустинг». |

## Ответы

### 200 — Товары добавлены или обновлены в автодобавлении

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| below_min_price | array<actions.v2.ActionsAutoAddProductsUpdateResponse.BelowMinPrice> |  | Список товаров с ценой ниже минимальной. |
| below_min_price[].key | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| below_min_price[].value | number (double) |  | Цена товара. |
| deactivated_ids | array<string> |  | Идентификаторы товаров, которые удалены из акции. |
| extremely_low_price | array<actions.v2.ActionsAutoAddProductsUpdateResponse.ExtremelyLowPrice> |  | Список товаров со скидкой больше 70%. |
| extremely_low_price[].key | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| extremely_low_price[].value | number (double) |  | Цена товара. |
| failed_price | array<actions.v2.ActionsAutoAddProductsUpdateResponse.FailedPrice> |  | Список товаров, которые не прошли валидацию по цене. |
| failed_price[].key | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| failed_price[].value | number (double) |  | Значение проблемной цены: - максимальная цена товара для автодобавления в акцию, если цена товара её превышает; - цена со скидкой 95%, если скидка на товар больше 95%. |
| product_ids | array<string> |  | Идентификаторы товаров, которые получилось добавить или обновить. |
| rejected | array<actions.v2.ActionsAutoAddProductsUpdateResponse.Rejected> |  | Идентификаторы товаров, которые не получилось добавить или обновить. |
| rejected[].product_id | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| rejected[].reason | string |  | Причина, по которой не получилось добавить или обновить товар. |
| warnings | array<actions.v2.ActionsAutoAddProductsUpdateResponse.WarningInfo> |  | Список предупреждений по товарам. |
| warnings[].product_id | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| warnings[].reason | string |  | Предупреждение. |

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
