---
spec: seller
path: /v1/product/stairway-discount/by-quantity/get
method: POST
operation_id: ProductAPI_GetProductStairwayDiscountByQuantity
tags: [BetaMethod]
deprecated: false
---

# POST /v1/product/stairway-discount/by-quantity/get

**operationId:** `ProductAPI_GetProductStairwayDiscountByQuantity`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить информацию о скидке от количества**

Возвращает информацию о скидке на товар в зависимости от его количества в заказе. Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1719-Novye-metody-dlia-raboty-so-skidkoi-ot-kolichestva/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetProductStairwayDiscountByQuantityRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<string> | да | Список идентификаторов товара в системе Ozon — SKU. |

## Ответы

### 200 — Информация получена

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| stairways | array<v1GetProductStairwayDiscountByQuantityResponseStairways> |  | Информация о скидке от количества по конкретному товару. |
| stairways[].enabled | boolean |  | `true`, если скидка от количества включена. |
| stairways[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| stairways[].stairway.steps | array<v1GetProductStairwayDiscountByQuantityResponseStairwaysStairwayStep> |  | Информация об уровнях скидки. |
| stairways[].status | object (StatusEnum) |  |  |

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
