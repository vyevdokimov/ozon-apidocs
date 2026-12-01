---
spec: seller
path: /v1/fbp/draft/direct/timeslot/get
method: POST
operation_id: FbpDraftDirectGetTimeslot
tags: [DraftDirectFBP]
deprecated: false
---

# POST /v1/fbp/draft/direct/timeslot/get

**operationId:** `FbpDraftDirectGetTimeslot`  
**Теги:** DraftDirectFBP  
**Статус:** актуален

**Получить список таймслотов для прямой поставки**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpDraftDirectGetTimeslotRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| bundle_id | string | да | Идентификатор провалидированного списка товаров. |
| interval_end | string (date-time) | да | Дата окончания нужного периода доступных таймслотов. |
| interval_start | string (date-time) | да | Дата начала нужного периода доступных таймслотов. |
| warehouse_id | integer (int64) | да | Идентификатор склада продавца. |

## Ответы

### 200 — Список таймслотов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| reasons | array<v1FbpDraftDirectGetTimeslotResponseEmptyTimeslotsReason> |  | Причины отсутствия таймслотов: - `EMPTY_TIMESLOTS_REASON_UNSPECIFIED` — не определено; - `LOGISTICS_UNKNOWN` — неизвестная ошибка на стороне логистики; - `NO_ROUTE` — нет маршрута; - `NO_ROUTE_SCHEDULES` — нет расписания на маршруте; - `NO_LOGISTICS_CAPACITY` — недостаточно доступных слотов на маршруте; - `SCHEDULE_UNKNOWN` — неизвестная ошибка на стороне расписаний; - `NOT_ENOUGH_CAPACITY` — недостаточно доступных слотов на складе; - `NOT_ENOUGH_TRUCKS` — недостаточно машиномест; - `LIMITS_NOT_AVAILABLE` — не настроены лимиты на складе; - `CROSS_DOCK_RESERVE_MISSING` — не забронирован кросс-… |
| reasons | array<v1FbpDraftDirectGetTimeslotResponseEmptyTimeslotsReason> |  | Причины отсутствия таймслотов: - `EMPTY_TIMESLOTS_REASON_UNSPECIFIED` — не определено; - `LOGISTICS_UNKNOWN` — неизвестная ошибка на стороне логистики; - `NO_ROUTE` — нет маршрута; - `NO_ROUTE_SCHEDULES` — нет расписания на маршруте; - `NO_LOGISTICS_CAPACITY` — недостаточно доступных слотов на маршруте; - `SCHEDULE_UNKNOWN` — неизвестная ошибка на стороне расписаний; - `NOT_ENOUGH_CAPACITY` — недостаточно доступных слотов на складе; - `NOT_ENOUGH_TRUCKS` — недостаточно машиномест; - `LIMITS_NOT_AVAILABLE` — не настроены лимиты на складе; - `CROSS_DOCK_RESERVE_MISSING` — не забронирован кросс-… |
| timeslots | array<v1FbpDraftDirectGetTimeslotResponseTimeslot> |  | Список доступных таймслотов. |
| timeslots[].timeslot_end | string (date-time) |  | Zaman aralığı bitiş tarihi. |
| timeslots[].timeslot_start | string (date-time) |  | Zaman aralığı başlangıç tarihi. |
| warehouse_timezone_name | string |  | Часовой пояс склада продавца. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
