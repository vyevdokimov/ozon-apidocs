---
spec: seller
path: /v1/fbp/archive/get
method: POST
operation_id: FbpAPI_FbpArchiveGet
tags: [DeliveryFBP]
deprecated: false
---

# POST /v1/fbp/archive/get

**operationId:** `FbpAPI_FbpArchiveGet`  
**Теги:** DeliveryFBP  
**Статус:** актуален

**Получить информацию о завершённой поставке**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpArchiveGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_id | string | да | Идентификатор поставки. |

## Ответы

### 200 — Информация о завершённой поставке

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| act_file_uuid | string |  | Идентификатор акта приёмки. |
| bundle_id | string |  | Идентификатор провалидированного списка товаров. |
| bundle_sku_summary.rounded_total_volume_in_litres | number (double) |  | Общий объём товаров в литрах. |
| bundle_sku_summary.total_items_count | integer (int64) |  | Количество SKU в поставке. |
| bundle_sku_summary.total_quantity | integer (int64) |  | Количество единиц товаров в поставке. |
| business_flow_type_id | integer (int64) |  | Идентификатор типа поставки. |
| created_date | string (date-time) |  | Дата и время создания заявки на поставку. |
| decline_reason.code | string |  | Код причины отклонения поставки: - `DECLINE_REASON_CODE_UNSPECIFIED` — не определён; - `CANNOT_CREATE_SUPPLY_ON_TPF` — не удалось создать поставку на стороне 3PF; - `DROP_OFF_POINT_CLOSED` — дроп-офф точка закрыта; - `CODE_SUPPLY_LOST` — поставка потеряна; - `COURIER_PICK_UP_REJECTED_BY_SELLER` — продавец отказался от забора поставки курьером; - `BONDED_DOCUMENTS_REJECTED_BY_WAREHOUSE` — проблемы с бондовыми документами. |
| decline_reason.message | string |  | Описание причины отклонения. |
| delivery_details.direct_details.by_seller_details.driver_name | string |  | ФИО водителя. |
| delivery_details.direct_details.by_seller_details.vehicle_registration_number | string |  | Регистрационный номер транспорта. |
| delivery_details.direct_details.by_seller_details.vehicle_type | string |  | Тип транспорта. |
| delivery_details.direct_details.by_tpl_details.tracking_number | string |  | Трек-номер отправления. |
| delivery_details.direct_details.by_tpl_details.transport_company_name | string |  | Название транспортной компании. |
| delivery_details.direct_details.timeslot_details.timeslot | object (v1fbpTimeslot) |  |  |
| delivery_details.direct_details.timeslot_details.timeslot_reservation_id | string |  | Идентификатор бронирования интервала поставки. |
| delivery_details.drop_off_point.id | integer (int64) |  | Идентификатор drop-off пункта. |
| delivery_details.drop_off_point.province_uuid | string |  | Уникальный идентификатор провинции. |
| delivery_details.drop_off_point.timeslot.timeslot_end | string (date-time) |  | Время окончания таймслота по UTC. |
| delivery_details.drop_off_point.timeslot.timeslot_start | string (date-time) |  | Время начала таймслота по UTC. |
| delivery_details.pickup_details.address | string |  | Адрес. |
| delivery_details.pickup_details.comment | string |  | Комментарий. |
| delivery_details.pickup_details.date | string (date-time) |  | Дата доставки. |
| delivery_details.pickup_details.sender_name | string |  | ФИО отправителя. |
| delivery_details.pickup_details.sender_phone | string |  | Номер телефона отправителя. |
| delivery_details.supply_type | object (DeliveryDetailsSupplyType) |  |  |
| has_act | boolean |  | `true`, если был сформирован акт приёмки. |
| has_label | boolean |  | `true`, если были сформированы этикетки. |
| id | integer (int64) |  | Номер записи в архиве. |
| order_draft_id | integer (int64) |  | Идентификатор черновика поставки. |
| order_number | string |  | Идентификатор завершённой поставки. |
| package_units_count | integer (int32) |  | Количество грузомест. |
| receive_date | string (date-time) |  | Дата и время принятия поставки. |
| row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |
| status | object (v1ArchiveStatusEnum) |  |  |
| supply_id | string |  | Идентификатор поставки. |
| warehouse_id | integer (int64) |  | Идентификатор склада. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
