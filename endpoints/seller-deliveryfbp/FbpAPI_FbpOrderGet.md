---
spec: seller
path: /v1/fbp/order/get
method: POST
operation_id: FbpAPI_FbpOrderGet
tags: [DeliveryFBP]
deprecated: false
---

# POST /v1/fbp/order/get

**operationId:** `FbpAPI_FbpOrderGet`  
**Теги:** DeliveryFBP  
**Статус:** актуален

**Получить информацию о конкретной поставке**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpOrderGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_id | string | да | Идентификатор поставки. |

## Ответы

### 200 — Детали поставки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| attention_reasons | array<v1OrderAttentionTypeEnum> |  | Причины предупреждения: - `ORDER_ATTENTION_TYPE_UNSPECIFIED` — не определена; - `OLD` — устаревшая заявка; - `TIME_SLOT_EXPIRED` — таймслот просрочен. |
| attention_reasons | array<v1OrderAttentionTypeEnum> |  | Причины предупреждения: - `ORDER_ATTENTION_TYPE_UNSPECIFIED` — не определена; - `OLD` — устаревшая заявка; - `TIME_SLOT_EXPIRED` — таймслот просрочен. |
| bundle_uuid | string |  | Идентификатор товарного состава. |
| can_be_cancelled | boolean |  | `true`, если заявку можно отменить. |
| cancellation_state.cancellation_error.error_code | object (CancellationErrorCode) |  |  |
| cancellation_state.cancellation_error.message | string |  | Описание ошибки. |
| cancellation_state.cancellation_status | object (v1CancellationStateStatus) |  |  |
| created_date | string (date-time) |  | Дата создания поставки. |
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
| draft_id | integer (int64) |  | Идентификатор черновика. |
| has_consignment_note | boolean |  | `true`, если есть подписанные документы. |
| has_label | boolean |  | `true`, если есть этикетки. |
| id | integer (int64) |  | Идентификатор заявки на поставку. |
| locked | boolean |  | `true`, если нельзя редактировать поставку. |
| order_number | string |  | Номер поставки. |
| package_units_count | integer (int32) |  | Количество грузомест. |
| receive_date | string (date-time) |  | Дата и время принятия поставки. |
| row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |
| status | object (v1OrderStatusEnum) |  |  |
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
