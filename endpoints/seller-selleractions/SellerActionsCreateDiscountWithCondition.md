---
spec: seller
path: /v1/seller-actions/create/discount-with-condition
method: POST
operation_id: SellerActionsCreateDiscountWithCondition
tags: [SellerActions]
deprecated: false
---

# POST /v1/seller-actions/create/discount-with-condition

**operationId:** `SellerActionsCreateDiscountWithCondition`  
**Теги:** SellerActions  
**Статус:** актуален

**Создать акцию с механикой «Скидка от суммы заказа»**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1872-Novye-metody-dlia-raboty-s-aktsiiami-sellera) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SellerActionsCreateDiscountWithConditionRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_end | string (date-time) | да | Дата и время окончания акции. |
| date_start | string (date-time) | да | Дата и время начала акции. |
| discount_type | object (v1SellerActionsCreateDiscountWithConditionRequestDiscountTypeEnum) | да |  |
| discount_value | number (float) | да | Размер скидки. |
| min_order_amount | number (double) | да | Сумма заказа, с которой действует скидка. |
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
