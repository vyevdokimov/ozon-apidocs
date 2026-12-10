---
spec: seller
path: /v1/delivery/check
method: POST
operation_id: DeliveryCheck
tags: [DeliveryAPI]
deprecated: false
---

# POST /v1/delivery/check

**operationId:** `DeliveryCheck`  
**Теги:** DeliveryAPI  
**Статус:** актуален

**Проверить необходимость указания электронной почты покупателя**

Проверяет, нужно ли указывать электронную почту покупателя для того, чтобы создать заказ.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1DeliveryCheckRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| client_phone | string | да | Номер телефона покупателя. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| is_possible | boolean |  | Необходимость указания электронной почты: - `true` — электронную почту указывать не нужно; - `false` — укажите электронную почту покупателя в запросе [/v2/order/create](#operation/OrderAPI_OrderCreate) в параметре `buyer.email`. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
