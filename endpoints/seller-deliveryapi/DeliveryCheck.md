---
spec: seller
path: /v1/delivery/check
method: POST
operation_id: DeliveryCheck
tags: [DeliveryAPI]
deprecated: true
---

# POST /v1/delivery/check

**operationId:** `DeliveryCheck`  
**Теги:** DeliveryAPI  
**Статус:** устарел (deprecated)

**Проверить доступность доставки для покупателя**

Метод устаревает и будет отключён. Проверяет доступность доставки Ozon для покупателя. Не учитывает ограничения по сумме покупки, категории товаров и географии.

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
| is_possible | boolean |  | `true`, если доставка доступна. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
