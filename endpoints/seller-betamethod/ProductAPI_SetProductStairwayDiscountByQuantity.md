---
spec: seller
path: /v1/product/stairway-discount/by-quantity/set
method: POST
operation_id: ProductAPI_SetProductStairwayDiscountByQuantity
tags: [BetaMethod]
deprecated: false
---

# POST /v1/product/stairway-discount/by-quantity/set

**operationId:** `ProductAPI_SetProductStairwayDiscountByQuantity`  
**Теги:** BetaMethod  
**Статус:** актуален

**Управлять скидкой от количества**

Устанавливает или удаляет скидку на товар в зависимости от его количества в заказе. Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1719-Novye-metody-dlia-raboty-so-skidkoi-ot-kolichestva/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SetProductStairwayDiscountByQuantityRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| stairways | array<v1SetProductStairwayDiscountByQuantityRequestStairways> | да | Информация о скидке от количества по товарам. |
| stairways[].enabled | boolean | да | `true`, чтобы включить скидку. |
| stairways[].sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |
| stairways[].stairway.steps | array<v1SetProductStairwayDiscountByQuantityRequestStairwaysStairwayStep> | да | Информация об уровнях скидки. Количество уровней — от 1 до 4. |
| stairways[].stairway.steps | array<v1SetProductStairwayDiscountByQuantityRequestStairwaysStairwayStep> |  | Информация об уровнях скидки. Количество уровней — от 1 до 4. |
| suppress_warnings | boolean |  | Передайте `true`, чтобы игнорировать предупреждения и установить скидку. |

## Ответы

### 200 — Настройки скидки изменены

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| accepted | boolean |  | `true`, если запрос принят. Используйте метод [/v1/product/stairway-discount/by-quantity/get](#operation/ProductAPI_GetProductStairwayDiscountByQuantity), чтобы узнать результат изменения скидки. |
| errors | array<v1SetProductStairwayDiscountByQuantityResponseError> |  | Описание ошибок. |
| errors[].data | array<ErrorData> |  | Описание ошибки или предупреждения. |
| errors[].data | array<ErrorData> |  | Описание ошибки или предупреждения. |
| errors[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| warnings | array<v1SetProductStairwayDiscountByQuantityResponseError> |  | Описание предупреждения. |
| warnings[].data | array<ErrorData> |  | Описание ошибки или предупреждения. |
| warnings[].data | array<ErrorData> |  | Описание ошибки или предупреждения. |
| warnings[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |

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
