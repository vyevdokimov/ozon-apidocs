---
spec: seller
path: /v1/fbp/draft/drop-off/point/list
method: POST
operation_id: FbpDraftDropOffPointList
tags: [DraftDropOffFBP]
deprecated: false
---

# POST /v1/fbp/draft/drop-off/point/list

**operationId:** `FbpDraftDropOffPointList`  
**Теги:** DraftDropOffFBP  
**Статус:** актуален

**Получить список drop-off пунктов в провинции**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpDraftDropOffPointListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| next_page_number | integer (int32) |  | Следующий номер страницы. |
| page_size | integer (int32) | да | Количество элементов на странице. |
| province_uuid | string | да | Уникальный идентификатор провинции. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Список drop-off пунктов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| drop_off_points | array<FbpDraftDropOffPointListResponseDropOffPoint> |  | Список drop-off пунктов. |
| drop_off_points[].city | string |  | Город. |
| drop_off_points[].drop_off_point_id | integer (int64) |  | Идентификатор drop-off пункта. |
| drop_off_points[].nearest_drop_off_date | string (date-time) |  | Ближайшая дата отгрузки. |
| drop_off_points[].point_address | string |  | Адрес drop-off пункта. |
| drop_off_points[].province_uuid | string |  | Уникальный идентификатор провинции. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
