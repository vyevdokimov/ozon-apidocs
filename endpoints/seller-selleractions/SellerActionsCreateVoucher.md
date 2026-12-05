---
spec: seller
path: /v1/seller-actions/create/voucher
method: POST
operation_id: SellerActionsCreateVoucher
tags: [SellerActions]
deprecated: false
---

# POST /v1/seller-actions/create/voucher

**operationId:** `SellerActionsCreateVoucher`  
**Теги:** SellerActions  
**Статус:** актуален

**Создать акцию с механикой «Скидка по промокоду»**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1872-Novye-metody-dlia-raboty-s-aktsiiami-sellera) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SellerActionsCreateVoucherRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| budget | integer (int64) | да | Бюджет акции. Если бюджет закончится, акция остановится. |
| date_end | string (date-time) | да | Дата и время окончания акции. |
| date_start | string (date-time) | да | Дата и время начала акции. |
| discount_type | object (v1SellerActionsCreateVoucherRequestDiscountTypeEnum) | да |  |
| discount_value | number (double) | да | Размер скидки. |
| title | string | да | Название акции. |
| user_ids | array<string> |  | Идентификаторы пользователей, которым доступен промокод. |
| voucher_parameters.count_codes | integer (uint64) | да | Количество промокодов. |
| voucher_parameters.is_private | boolean | да | `true`, если промокод в открытом доступе. |
| voucher_parameters.type | object (v1SellerActionsCreateVoucherRequestVoucherParameterTypeEnum) | да |  |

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
