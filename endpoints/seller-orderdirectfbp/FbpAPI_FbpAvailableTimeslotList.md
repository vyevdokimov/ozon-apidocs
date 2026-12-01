---
spec: seller
path: /v1/fbp/order/direct/timeslot/list
method: POST
operation_id: FbpAPI_FbpAvailableTimeslotList
tags: [OrderDirectFBP]
deprecated: false
---

# POST /v1/fbp/order/direct/timeslot/list

**operationId:** `FbpAPI_FbpAvailableTimeslotList`  
**Теги:** OrderDirectFBP  
**Статус:** актуален

**Получить список таймслотов для поставки**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpAvailableTimeslotListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| interval_end | string (date-time) | да | Дата окончания нужного периода доступных таймслотов. |
| interval_start | string (date-time) | да | Дата начала нужного периода доступных таймслотов. |
| supply_id | string | да | Идентификатор заявки на поставку. |

## Ответы

### 200 — Список таймслотов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| reasons | array<v1FbpAvailableTimeslotListResponseEmptyTimeslotsReason> |  | Причины отсутствия таймслотов: - `EMPTY_TIMESLOTS_REASON_UNSPECIFIED` — не определено; - `LOGISTICS_UNKNOWN` — неизвестная ошибка на стороне логистики; - `NO_ROUTE` — нет маршрута; - `NO_ROUTE_SCHEDULES` — нет расписания на маршруте; - `NO_LOGISTICS_CAPACITY` — недостаточно доступных слотов на маршруте; - `SCHEDULE_UNKNOWN` — неизвестная ошибка на стороне расписаний; - `NOT_ENOUGH_CAPACITY` — недостаточно доступных слотов на складе; - `NOT_ENOUGH_TRUCKS` — недостаточно машиномест; - `LIMITS_NOT_AVAILABLE` — не настроены лимиты на складе; - `CROSS_DOCK_RESERVE_MISSING` — не забронирован кросс-… |
| reasons | array<v1FbpAvailableTimeslotListResponseEmptyTimeslotsReason> |  | Причины отсутствия таймслотов: - `EMPTY_TIMESLOTS_REASON_UNSPECIFIED` — не определено; - `LOGISTICS_UNKNOWN` — неизвестная ошибка на стороне логистики; - `NO_ROUTE` — нет маршрута; - `NO_ROUTE_SCHEDULES` — нет расписания на маршруте; - `NO_LOGISTICS_CAPACITY` — недостаточно доступных слотов на маршруте; - `SCHEDULE_UNKNOWN` — неизвестная ошибка на стороне расписаний; - `NOT_ENOUGH_CAPACITY` — недостаточно доступных слотов на складе; - `NOT_ENOUGH_TRUCKS` — недостаточно машиномест; - `LIMITS_NOT_AVAILABLE` — не настроены лимиты на складе; - `CROSS_DOCK_RESERVE_MISSING` — не забронирован кросс-… |
| timeslots | array<fbpv1Timeslot> |  | Список доступных таймслотов. |
| timeslots[].timeslot_end | string (date-time) |  | Дата окончания таймслота. |
| timeslots[].timeslot_start | string (date-time) |  | Дата начала таймслота. |
| warehouse_timezone_name | string |  | Часовой пояс склада продавца. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
