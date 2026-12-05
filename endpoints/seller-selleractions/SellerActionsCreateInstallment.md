---
spec: seller
path: /v1/seller-actions/create/installment
method: POST
operation_id: SellerActionsCreateInstallment
tags: [SellerActions]
deprecated: false
---

# POST /v1/seller-actions/create/installment

**operationId:** `SellerActionsCreateInstallment`  
**Теги:** SellerActions  
**Статус:** актуален

**Создать акцию с механикой «Беспроцентная рассрочка»**

Период рассрочки — 6 месяцев. Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1872-Novye-metody-dlia-raboty-s-aktsiiami-sellera) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SellerActionsCreateInstallmentRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_start | string (date-time) | да | Дата и время начала акции. |
| title | string | да | Название акции. |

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
