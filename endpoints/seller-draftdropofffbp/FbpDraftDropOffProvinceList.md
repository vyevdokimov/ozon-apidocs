---
spec: seller
path: /v1/fbp/draft/drop-off/province/list
method: POST
operation_id: FbpDraftDropOffProvinceList
tags: [DraftDropOffFBP]
deprecated: false
---

# POST /v1/fbp/draft/drop-off/province/list

**operationId:** `FbpDraftDropOffProvinceList`  
**Теги:** DraftDropOffFBP  
**Статус:** актуален

**Получить список провинций**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpDraftDropOffProvinceListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Список провинций

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| provinces | array<FbpDraftDropOffProvinceListResponseProvince> |  | Список провинций. |
| provinces[].name | string |  | Название провинции. |
| provinces[].points_count | integer (int32) |  | Количество пунктов на карте. |
| provinces[].province_uuid | string |  | Уникальный идентификатор провинции. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
