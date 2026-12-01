---
spec: seller
path: /v1/fbp/draft/direct/seller-dlv/create
method: POST
operation_id: FbpDraftDirectSellerDlvCreate
tags: [DraftDirectFBP]
deprecated: false
---

# POST /v1/fbp/draft/direct/seller-dlv/create

**operationId:** `FbpDraftDirectSellerDlvCreate`  
**Теги:** DraftDirectFBP  
**Статус:** актуален

**Создать черновик с доставкой силами продавца**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpDraftDirectSellerDlvCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| bundle_id | string | да | Идентификатор провалидированного списка товаров. |
| delivery_details.driver_name | string | да | ФИО водителя. |
| delivery_details.timeslot_start | string (date-time) | да | Начало таймслота. |
| delivery_details.vehicle_number | string | да | Номер автомобиля. |
| delivery_details.vehicle_type | string | да | Тип автомобиля. |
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
