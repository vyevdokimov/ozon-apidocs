---
spec: seller
path: /v1/seller-actions/create/multi-level-discount
method: POST
operation_id: SellerActionsCreateMultiLevelDiscount
tags: [SellerActions]
deprecated: false
---

# POST /v1/seller-actions/create/multi-level-discount

**operationId:** `SellerActionsCreateMultiLevelDiscount`  
**Теги:** SellerActions  
**Статус:** актуален

**Создать акцию с механикой «Многоуровневая скидка от суммы»**

Товары в акцию добавляются автоматически, использовать метод [/v1/seller-actions/products/add](#operation/SellerActionsProductsAdd) не нужно. Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1872-Novye-metody-dlia-raboty-s-aktsiiami-sellera) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SellerActionsCreateMultiLevelDiscountRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_end | string (date-time) | да | Дата и время окончания акции. |
| date_start | string (date-time) | да | Дата и время начала акции. |
| discount_levels | array<v1SellerActionsCreateMultiLevelDiscountRequestDiscountLevel> | да | Уровни скидки. |
| discount_levels[].discount_value | number (double) | да | Размер скидки. |
| discount_levels[].order_amount | number (double) | да | Минимальная сумма заказа. |
| discount_type | object (v1SellerActionsCreateMultiLevelDiscountRequestDiscountTypeEnum) | да |  |
| is_legal_entities_segment | boolean |  | `true`, если акция только для юридических лиц. |
| title | string |  | Название акции. |

## Ответы

### 200 — Акция создана

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | integer (uint64) |  | Идентификатор акции. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
