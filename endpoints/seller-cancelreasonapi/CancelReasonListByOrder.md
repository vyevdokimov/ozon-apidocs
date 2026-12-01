---
spec: seller
path: /v1/cancel-reason/list-by-order
method: POST
operation_id: CancelReasonListByOrder
tags: [CancelReasonAPI]
deprecated: false
---

# POST /v1/cancel-reason/list-by-order

**operationId:** `CancelReasonListByOrder`  
**Теги:** CancelReasonAPI  
**Статус:** актуален

**Причины отмены заказа**

Возвращает возможные причины отмены для заказа.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1CancelReasonListByOrderRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_number | string | да | Номер заказа. |

## Ответы

### 200 — Причины отмены заказа

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| reasons | array<v1CancelReasonListByOrderResponseReason> |  | Информация о причинах отмены. |
| reasons[].id | integer (int64) |  | Идентификатор причины отмены: - `501` — «Ozon перенёс срок доставки»; - `502` — «Отменили часть товаров из заказа»; - `503` — «Не применилась скидка или промокод»; - `504` — «Хочу изменить заказ и оформить заново»; - `505` — «Слишком долго ждать»; - `506` — «Нашёл дешевле»; - `508` — «Не нашёл нужную причину»; - `710` — «Указал неверный адрес». |
| reasons[].name | string |  | Причина отмены. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
