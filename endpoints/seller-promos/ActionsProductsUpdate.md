---
spec: seller
path: /v1/actions/products/update
method: POST
operation_id: ActionsProductsUpdate
tags: [Promos]
deprecated: false
---

# POST /v1/actions/products/update

**operationId:** `ActionsProductsUpdate`  
**Теги:** Promos  
**Статус:** актуален

**Добавить или обновить товар в акции**

До 13 октября 2026 года метод работает аналогично /v1/actions/products/activate , изменить цену на карточке товара с помощью метода не получится.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `actions.v1.ActionsProductsUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | integer (uint64) | да | Идентификатор акции. Получите методом [/v1/actions](#operation/Promos). |
| products | array<actions.v1.ActionsProductsUpdateRequest.Product> | да | Список товаров. |
| products[].action_price.amount | string |  | Сумма. |
| products[].action_price.currency | string |  | Валюта. |
| products[].product_id | integer (uint64) | да | Идентификатор товара в системе Ozon — `product_id`. |
| products[].stock | integer (uint64) |  | Количество единиц товара в акции «Промокоды». Не передавайте параметр для акций «Эластичный бустинг» и «Максимальный бустинг». |

## Ответы

### 200 — Товары добавлены или обновлены

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| active_product_ids | array<string> |  | Список идентификаторов товаров, которые добавлены в акцию. |
| deactivated_product_ids | array<string> |  | Список идентификаторов товаров, которые удалены из акции. |
| rejected | array<actions.v1.ActionsProductsUpdateResponse.Rejected> |  | Список товаров, которые не удалось добавить в акцию. |
| rejected[].product_id | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| rejected[].reason | string |  | Причина, по которой товар не добавлен в акцию. |
| warnings | array<actions.v1.ActionsProductsUpdateResponse.Warning> |  | Информация о причинах, из-за которых товары удалены из акции. |
| warnings[].product_id | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| warnings[].reason | string |  | Причина, по которой товар удалён из акции. |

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
