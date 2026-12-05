---
spec: seller
path: /v1/fbp/order/drop-off/timetable
method: POST
operation_id: FbpAPI_FbpOrderDropOffTimetable
tags: [OrderDropOffFBP]
deprecated: false
---

# POST /v1/fbp/order/drop-off/timetable

**operationId:** `FbpAPI_FbpOrderDropOffTimetable`  
**Теги:** OrderDropOffFBP  
**Статус:** актуален

**Получить график работы drop-off пункта**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpOrderDropOffTimetableRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| drop_off_point_id | integer (int64) | да | Идентификатор drop-off пункта. |
| province_uuid | string | да | Уникальный идентификатор провинции. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — График работы получен

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| calendar | array<v1FbpOrderDropOffTimetableResponseCalendar> |  | Информация о графике работы drop-off пункта. |
| calendar[].calendar_item.break_hours | object (v1FbpOrderDropOffTimetableResponseCalendarCalendarItemTimeslotWithTimeBreak) |  |  |
| calendar[].calendar_item.is_holiday | boolean |  | `true`, если выходной день. |
| calendar[].calendar_item.opening_hours | object (v1FbpOrderDropOffTimetableResponseCalendarCalendarItemTimeslotWithTime) |  |  |
| calendar[].day_of_week | object (v1DayOfWeek) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
