---
spec: seller
path: /v1/fbp/archive/list
method: POST
operation_id: FbpAPI_FbpArchiveList
tags: [DeliveryFBP]
deprecated: false
---

# POST /v1/fbp/archive/list

**operationId:** `FbpAPI_FbpArchiveList`  
**Теги:** DeliveryFBP  
**Статус:** актуален

**Получить список завершённых поставок**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpArchiveListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| count | string (int32) | да | Количество элементов в ответе. |
| last_id | string (int64) |  | Идентификатор последнего значения на странице. Оставьте это поле пустым при выполнении первого запроса. Чтобы получить следующие значения, укажите `last_id` из ответа предыдущего запроса. |

## Ответы

### 200 — Список завершённых поставок

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | `true`, если в ответе вернулись не все значения. |
| items | array<v1FbpArchiveListResponseItem> |  | Завершённые поставки. |
| items[].act_file_uuid | string |  | Идентификатор акта приёмки. |
| items[].bundle_id | string |  | Идентификатор провалидированного списка товаров. |
| items[].bundle_sku_summary.rounded_total_volume_in_litres | number (double) |  | Общий объём товаров в литрах. |
| items[].bundle_sku_summary.total_items_count | integer (int64) |  | Количество SKU в поставке. |
| items[].bundle_sku_summary.total_quantity | integer (int64) |  | Количество единиц товаров в поставке. |
| items[].created_date | string (date-time) |  | Дата создания заявки на поставку. |
| items[].decline_reason.code | string |  | Код причины отклонения поставки: - `DECLINE_REASON_CODE_UNSPECIFIED` — не определён; - `CANNOT_CREATE_SUPPLY_ON_TPF` — не удалось создать поставку на стороне 3PF; - `DROP_OFF_POINT_CLOSED` — дроп-офф точка закрыта; - `CODE_SUPPLY_LOST` — поставка потеряна; - `COURIER_PICK_UP_REJECTED_BY_SELLER` — продавец отказался от забора поставки курьером; - `BONDED_DOCUMENTS_REJECTED_BY_WAREHOUSE` — проблемы с бондовыми документами. |
| items[].decline_reason.message | string |  | Описание причины отклонения. |
| items[].delivery_details.direct_details | object (v1DeliveryDetailsDirectDetails) |  |  |
| items[].delivery_details.drop_off_point | object (DeliveryDetailsDropOffPointDetails) |  |  |
| items[].delivery_details.pickup_details | object (v1DeliveryDetailsPickUpDetails) |  |  |
| items[].delivery_details.supply_type | object (DeliveryDetailsSupplyType) |  |  |
| items[].external_order_id | string |  | Идентификатор завершённой поставки у партнёрского склада со своей системой учёта. |
| items[].has_act | boolean |  | `true`, если был сформирован акт приёмки. |
| items[].has_label | boolean |  | `true`, если были сформированы этикетки. |
| items[].order_draft_id | integer (int64) |  | Идентификатор черновика поставки. |
| items[].package_units_count | integer (int32) |  | Количество грузомест. |
| items[].receive_date | string (date-time) |  | Дата и время принятия поставки. |
| items[].row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |
| items[].status | object (v1ArchiveStatusEnum) |  |  |
| items[].supply_id | string |  | Идентификатор поставки. |
| items[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| items[].whc_order_id | integer (int64) |  | Идентификатор завершённой поставки у партнёрского склада. |
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
