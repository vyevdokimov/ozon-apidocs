---
spec: seller
path: /v1/fbp/draft/direct/tpl-dlv/create
method: POST
operation_id: FbpAPI_FbpDraftDirectTplDlvCreate
tags: [DraftDirectFBP]
deprecated: false
---

# POST /v1/fbp/draft/direct/tpl-dlv/create

**operationId:** `FbpAPI_FbpDraftDirectTplDlvCreate`  
**Теги:** DraftDirectFBP  
**Статус:** актуален

**Создать черновик заявки на доставку сторонней транспортной компанией**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpDraftDirectTplDlvCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| bundle_id | string | да | Идентификатор комплекта. |
| delivery_details.timeslot_start | string (date-time) | да | Время начала таймслота по местному времени. |
| delivery_details.tracking_number | string | да | Трек-номер отправления. |
| delivery_details.transport_company_name | string | да | Название транспортной компании. |
| package_units_count | integer (int32) | да | Количество грузомест. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Статус генерации

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| draft_id | integer (int64) |  | Идентификатор черновика. |
| row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |
| supply_id | string |  | Идентификатор поставки. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
