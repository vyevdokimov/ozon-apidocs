---
spec: seller
path: /v1/actions/auto-add/products/update
method: POST
operation_id: ActionsAutoAddProductsUpdate
tags: [PromosBeta]
deprecated: true
---

# POST /v1/actions/auto-add/products/update

**operationId:** `ActionsAutoAddProductsUpdate`  
**Теги:** PromosBeta  
**Статус:** устарел (deprecated)

**Добавить или обновить товары в автодобавлении в акцию**

13 октября 2026 года отключим метод. Переключитесь на /v2/actions/auto-add/products/update . Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2009-Novye-metody-dlia-upravleniia-avtodobavleniem-tovarov-v-aktsii/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `actions.v1.ActionsAutoAddProductsUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | integer (uint64) |  | Идентификатор акции. |
| auto_add_date | string (date-time) |  | Дата и время автодобавления товаров в акцию из параметра `result.auto_add_dates` в ответе метода [/v1/actions](#operation/Promos). |
| to_update | array<actions.v1.ActionsAutoAddProductsUpdateRequest.ToUpdate> |  | Список товаров, которые нужно добавить или обновить в автодобавлении. |
| to_update[].action_price | number (double) |  | Цена товара по акции. Если передаёте нецелое число, цена округлится в большую сторону. |
| to_update[].currency | string |  | Валюта цены. |
| to_update[].product_id | integer (uint64) |  | Идентификатор товара, который нужно добавить или обновить. |
| to_update[].quantity | integer (uint64) |  | Количество товаров в акции. |

## Ответы

### 200 — Товары добавлены или обновлены в автодобавлении

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| below_min_price | array<actions.v1.ActionsAutoAddProductsUpdateResponse.BelowMinPrice> |  | Список товаров с ценой ниже минимальной. |
| below_min_price[].key | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| below_min_price[].value | number (double) |  | Цена товара. |
| extremely_low_price | array<actions.v1.ActionsAutoAddProductsUpdateResponse.ExtremelyLowPrice> |  | Список товаров со скидкой больше 70%. |
| extremely_low_price[].key | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| extremely_low_price[].value | number (double) |  | Цена товара. |
| failed_price | array<actions.v1.ActionsAutoAddProductsUpdateResponse.FailedPrice> |  | Список товаров, которые не прошли валидацию по цене. |
| failed_price[].key | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| failed_price[].value | number (double) |  | Значение проблемной цены: - Если цена товара больше `max_discount_price` — значение параметра `max_discount_price`; - Если скидка на товар больше 95% — цена со скидкой 95%. |
| rejected | array<actions.v1.ActionsAutoAddProductsUpdateResponse.Rejected> |  | Идентификаторы товаров, которые не получилось добавить или обновить. |
| rejected[].code | object (actions.v1.ActionsAutoAddProductsUpdateResponse.Rejected.Code.Enum) |  |  |
| rejected[].product_id | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| rejected[].reason | string |  | Причина, по которой не получилось добавить или обновить товар. |
| updated_ids | array<string> |  | Идентификаторы товаров, которые получилось добавить или обновить. |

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
