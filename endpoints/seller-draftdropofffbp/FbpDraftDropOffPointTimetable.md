---
spec: seller
path: /v1/fbp/draft/drop-off/point/timetable
method: POST
operation_id: FbpDraftDropOffPointTimetable
tags: [DraftDropOffFBP]
deprecated: false
---

# POST /v1/fbp/draft/drop-off/point/timetable

**operationId:** `FbpDraftDropOffPointTimetable`  
**Теги:** DraftDropOffFBP  
**Статус:** актуален

**Получить расписание работы drop-off пункта**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpDraftDropOffPointTimetableRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| drop_off_point_id | integer (int64) | да | Идентификатор drop-off пункта. |
| province_uuid | string | да | Уникальный идентификатор провинции. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Расписание работы

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| calendar | array<v1FbpDraftDropOffPointTimetableResponseCalendar> |  | Расписание работы drop-off пункта. |
| calendar[].calendar_item.break_hours | object (v1FbpDraftDropOffPointTimetableResponseCalendarCalendarItemTimeslotWithTime) |  |  |
| calendar[].calendar_item.is_holiday | boolean |  | `true`, если праздничный день. |
| calendar[].calendar_item.opening_hours | object (v1FbpDraftDropOffPointTimetableResponseCalendarCalendarItemTimeslotWithTimeOpening) |  |  |
| calendar[].day_of_week | object (v1DayOfWeek) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
