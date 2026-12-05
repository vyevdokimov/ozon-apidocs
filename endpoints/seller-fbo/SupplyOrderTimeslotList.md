---
spec: seller
path: /v2/supply-order/timeslot/list
method: POST
operation_id: SupplyOrderTimeslotList
tags: [FBO]
deprecated: false
---

# POST /v2/supply-order/timeslot/list

**operationId:** `SupplyOrderTimeslotList`  
**Теги:** FBO  
**Статус:** актуален

**Получить список доступных интервалов поставки**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `supply_order.v2.SupplyOrderTimeslotListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_id | integer (int64) | да | Идентификатор заявки на поставку. |

## Ответы

### 200 — Список интервалов поставки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| limit_exceeded.changes_limit | integer (int32) |  | Остаток доступных изменений интервала поставки. |
| timeslot_change_forbidden.error_reasons | array<supply_order.v2.SupplyOrderTimeslotListResponse.TimeslotChangeForbidden.ErrorReasons.Enum> |  | Причина, по которой нельзя изменить интервал поставки: - `INVALID_ORDER_STATE` — неверный статус заявки на поставку; - `IS_VIRTUAL` — заявка на поставку виртуальная; - `SET_TIMESLOT_DEADLINE_EXCEED` — заявка на поставку просрочена; - `ORDER_DOES_NOT_BELONG_TO_COMPANY` — заявка на поставку не принадлежит продавцу. |
| timeslot_change_forbidden.error_reasons | array<supply_order.v2.SupplyOrderTimeslotListResponse.TimeslotChangeForbidden.ErrorReasons.Enum> |  | Причина, по которой нельзя изменить интервал поставки: - `INVALID_ORDER_STATE` — неверный статус заявки на поставку; - `IS_VIRTUAL` — заявка на поставку виртуальная; - `SET_TIMESLOT_DEADLINE_EXCEED` — заявка на поставку просрочена; - `ORDER_DOES_NOT_BELONG_TO_COMPANY` — заявка на поставку не принадлежит продавцу. |
| timeslots_info.limitations.changes_count | integer (int64) |  | Количество изменений интервала поставки. |
| timeslots_info.limitations.changes_limit | integer (int64) |  | Остаток доступных изменений интервала поставки. |
| timeslots_info.timeslots | array<supply_order.v2.SupplyOrderTimeslotListResponse.TimeslotsInfo.Timeslots> |  | Список интервалов поставки. |
| timeslots_info.timeslots[].from | string (date-time) |  | Начало интервала по местному времени. |
| timeslots_info.timeslots[].to | string (date-time) |  | Конец интервала по местному времени. |
| timeslots_info.timezone.iana_name | string |  | Название часового пояса. |
| timeslots_info.timezone.offset | integer (int64) |  | Смещение часового пояса от UTC-0 в секундах. |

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
