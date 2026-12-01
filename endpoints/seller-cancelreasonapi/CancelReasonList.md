---
spec: seller
path: /v1/cancel-reason/list
method: POST
operation_id: CancelReasonList
tags: [CancelReasonAPI]
deprecated: false
---

# POST /v1/cancel-reason/list

**operationId:** `CancelReasonList`  
**Теги:** CancelReasonAPI  
**Статус:** актуален

**Причины отмены отправлений**

Возвращает возможные причины отмены отправлений и заказов.

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Причины отмены отправлений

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
