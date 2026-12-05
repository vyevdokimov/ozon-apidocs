---
spec: seller
path: /v1/fbp/draft/drop-off/create
method: POST
operation_id: FbpDraftDropOffCreate
tags: [DraftDropOffFBP]
deprecated: false
---

# POST /v1/fbp/draft/drop-off/create

**operationId:** `FbpDraftDropOffCreate`  
**Теги:** DraftDropOffFBP  
**Статус:** актуален

**Создать черновик для доставки в drop-off пункт**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpDraftDropOffCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| bundle_id | string | да | Идентификатор провалидированного списка товаров. |
| delivery_details.drop_off_date | string | да | Дата доставки. |
| delivery_details.drop_off_point_id | integer (int64) | да | Идентификатор drop-off пункта. |
| delivery_details.drop_off_province_uuid | string | да | Уникальный идентификатор провинции. |
| package_units_count | integer (int32) | да | Количество грузомест. |
| warehouse_id | integer (int64) | да | Идентификатор склада продавца. |

## Ответы

### 200 — Черновик создан

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| draft_id | integer (int64) |  | Идентификатор черновика. |
| row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |
| supply_id | string |  | Идентификатор заявки на поставку. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
