---
spec: seller
path: /v1/fbp/draft/drop-off/dlv/edit
method: POST
operation_id: FbpDraftDropOffDlvEdit
tags: [DraftDropOffFBP]
deprecated: false
---

# POST /v1/fbp/draft/drop-off/dlv/edit

**operationId:** `FbpDraftDropOffDlvEdit`  
**Теги:** DraftDropOffFBP  
**Статус:** актуален

**Отредактировать детали доставки для drop-off черновика**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpDraftDropOffDlvEditRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| drop_off_date | string | да | Дата доставки. |
| drop_off_point_id | integer (int64) | да | Идентификатор drop-off пункта. |
| drop_off_province_uuid | string | да | Уникальный идентификатор провинции. |
| row_version | integer (int64) | да | Идентификатор актуальной версии черновика. |
| supply_id | string | да | Идентификатор заявки на поставку. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
