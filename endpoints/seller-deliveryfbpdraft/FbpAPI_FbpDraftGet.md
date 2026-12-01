---
spec: seller
path: /v1/fbp/draft/get
method: POST
operation_id: FbpAPI_FbpDraftGet
tags: [DeliveryFBPDraft]
deprecated: false
---

# POST /v1/fbp/draft/get

**operationId:** `FbpAPI_FbpDraftGet`  
**Теги:** DeliveryFBPDraft  
**Статус:** актуален

**Получить информацию о черновике поставки**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpDraftGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_id | string | да | Идентификатор поставки. |

## Ответы

### 200 — Детали черновика поставки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| bundle_id | string |  | Идентификатор списка провалидированных товаров. |
| cancellation_state.cancellation_error.error_code | object (CancellationErrorCode) |  |  |
| cancellation_state.cancellation_error.message | string |  | Описание ошибки. |
| cancellation_state.cancellation_status | object (v1CancellationStateStatus) |  |  |
| created_at | string (date-time) |  | Дата создания черновика. |
| decline_reason.failed_sku_ids | array<string> |  | Некорректные идентификаторы SKU. |
| decline_reason.message | string |  | Текст отказа. |
| deleted_at | string (date-time) |  | Дата удаления черновика. |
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
| editable | boolean |  | `true`, если черновик можно изменить. |
| id | integer (int64) |  | Идентификатор черновика. |
| is_cancelable | boolean |  | `true`, если черновик можно отменить. |
| is_deletable | boolean |  | `true`, если черновик можно удалить. |
| is_registration_available | boolean |  | `true`, если доступна регистрация. |
| locked | boolean |  | `true`, если черновик заблокирован. |
| package_units_count | integer (int32) |  | Количество грузомест. |
| row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |
| status | object (v1DraftStatusEnum) |  |  |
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
