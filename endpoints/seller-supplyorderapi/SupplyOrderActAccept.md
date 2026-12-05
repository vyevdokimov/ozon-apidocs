---
spec: seller
path: /v1/supply-order/act/accept
method: POST
operation_id: SupplyOrderActAccept
tags: [SupplyOrderAPI]
deprecated: false
---

# POST /v1/supply-order/act/accept

**operationId:** `SupplyOrderActAccept`  
**Теги:** SupplyOrderAPI  
**Статус:** актуален

**Согласовать акт**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `supply_order.v1.SupplyOrderActAcceptRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| act_id | integer (int64) | да | Идентификатор акта из методов [/v1/supply-order/act/summary/get](#operation/SupplyOrderActSummaryGet) или [/v1/supply-order/act/product/get](#operation/SupplyOrderActProductGet). |

## Ответы

### 200 — Акт согласован

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<supply_order.v1.SupplyOrderActAcceptResponse.ErrorReasons.Enum> |  | Ошибки при принятии акта: - `UNSPECIFIED` — не определена; - `INVALID_STATE` — некорректный статус; - `SUPPLY_WITH_UTD` — поставка с УПД. |
| error_reasons | array<supply_order.v1.SupplyOrderActAcceptResponse.ErrorReasons.Enum> |  | Ошибки при принятии акта: - `UNSPECIFIED` — не определена; - `INVALID_STATE` — некорректный статус; - `SUPPLY_WITH_UTD` — поставка с УПД. |
| operation_id | string |  | Идентификатор операции. |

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
