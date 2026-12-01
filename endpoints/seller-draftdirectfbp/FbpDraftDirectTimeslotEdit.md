---
spec: seller
path: /v1/fbp/draft/direct/timeslot/edit
method: POST
operation_id: FbpDraftDirectTimeslotEdit
tags: [DraftDirectFBP]
deprecated: false
---

# POST /v1/fbp/draft/direct/timeslot/edit

**operationId:** `FbpDraftDirectTimeslotEdit`  
**Теги:** DraftDirectFBP  
**Статус:** актуален

**Отредактировать таймслот в черновике**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpDraftDirectTimeslotEditRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| row_version | integer (int64) | да | Идентификатор актуальной версии черновика. |
| supply_id | string | да | Идентификатор заявки на поставку. |
| timeslot_start | string (date-time) | да | Начало таймслота. |

## Ответы

### 200 — Таймслот отредактирован

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<v1FbpDraftDirectTimeslotEditResponseReserveFailureType> |  | Причина ошибки: - `RESERVE_FAILURE_TYPE_UNSPECIFIED` — не определена; - `REQUEST_VALIDATION` — в запросе указана дата резервирования в прошлом; - `INVALID_RESERVE` — исходный резерв не найден, неактивен или уже содержит заявки, а его пытаются перезаписать; - `LOGISTICS_REASON` — ошибка на стороне логистики; - `SCHEDULE_REASON` — ошибка на стороне расписаний; - `NO_CAPACITY` — нет доступных слотов для резервирования. |
| error_reasons | array<v1FbpDraftDirectTimeslotEditResponseReserveFailureType> |  | Причина ошибки: - `RESERVE_FAILURE_TYPE_UNSPECIFIED` — не определена; - `REQUEST_VALIDATION` — в запросе указана дата резервирования в прошлом; - `INVALID_RESERVE` — исходный резерв не найден, неактивен или уже содержит заявки, а его пытаются перезаписать; - `LOGISTICS_REASON` — ошибка на стороне логистики; - `SCHEDULE_REASON` — ошибка на стороне расписаний; - `NO_CAPACITY` — нет доступных слотов для резервирования. |
| row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
