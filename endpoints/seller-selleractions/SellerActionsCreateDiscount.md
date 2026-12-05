---
spec: seller
path: /v1/seller-actions/create/discount
method: POST
operation_id: SellerActionsCreateDiscount
tags: [SellerActions]
deprecated: false
---

# POST /v1/seller-actions/create/discount

**operationId:** `SellerActionsCreateDiscount`  
**Теги:** SellerActions  
**Статус:** актуален

**Создать акцию с механикой «Скидка»**

Недоступен для продавцов из СНГ. Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1872-Novye-metody-dlia-raboty-s-aktsiiami-sellera) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SellerActionsCreateDiscountRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_end | string (date-time) | да | Дата и время окончания акции. |
| date_start | string (date-time) | да | Дата и время начала акции. |
| min_action_percent | number (double) | да | Минимальный процент скидки. |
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
