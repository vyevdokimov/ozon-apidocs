---
spec: seller
path: /v3/supply-order/list
method: POST
operation_id: SupplyOrderList
tags: [FBO]
deprecated: false
---

# POST /v3/supply-order/list

**operationId:** `SupplyOrderList`  
**Теги:** FBO  
**Статус:** актуален

**Список заявок на поставку на склад Ozon**

Учитываются заявки с поставкой на конкретный склад и через [виртуальный распределительный центр (вРЦ)](https://seller-edu.ozon.ru/fbo/scheme-of-work/about#чем-отличаются-процессы-при-заявках-через-врц-и-напрямую-на-склад). Вы можете отправить не больше 1800 запросов в час.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v3SupplyOrderListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.dropoff_warehouse_ids | array<string> |  | Идентификаторы пунктов отгрузки. |
| filter.order_number_search | string |  | Номер заявки на поставку. |
| filter.states | array<SupplyOrderListRequestFilterStateEnum> | да | Статус поставки: - `DATA_FILLING` — заполнение данных; - `READY_TO_SUPPLY` — готова к отгрузке; - `ACCEPTED_AT_SUPPLY_WAREHOUSE` — принята на точке отгрузки; - `IN_TRANSIT` — в пути; - `ACCEPTANCE_AT_STORAGE_WAREHOUSE` — приёмка на складе; - `REPORTS_CONFIRMATION_AWAITING` — согласование актов; - `REPORT_REJECTED` — спор; - `COMPLETED` — завершена; - `REJECTED_AT_SUPPLY_WAREHOUSE` — отказано в приёмке; - `CANCELLED` — отменена; - `OVERDUE` — просрочена. |
| filter.states | array<SupplyOrderListRequestFilterStateEnum> |  | Статус поставки: - `DATA_FILLING` — заполнение данных; - `READY_TO_SUPPLY` — готова к отгрузке; - `ACCEPTED_AT_SUPPLY_WAREHOUSE` — принята на точке отгрузки; - `IN_TRANSIT` — в пути; - `ACCEPTANCE_AT_STORAGE_WAREHOUSE` — приёмка на складе; - `REPORTS_CONFIRMATION_AWAITING` — согласование актов; - `REPORT_REJECTED` — спор; - `COMPLETED` — завершена; - `REJECTED_AT_SUPPLY_WAREHOUSE` — отказано в приёмке; - `CANCELLED` — отменена; - `OVERDUE` — просрочена. |
| filter.timeslot_from_range.from | string (date-time) |  | Дата начала. |
| filter.timeslot_from_range.timeslot_filter_type | object (TimeslotFromRangeTimeslotFilterTypeEnum) |  |  |
| filter.timeslot_from_range.to | string (date-time) |  | Дата окончания. |
| last_id | string |  | Идентификатор последнего значения на странице. При первом запросе оставьте это поле пустым. Чтобы получить следующие значения, укажите `last_id` из ответа предыдущего запроса. |
| limit | integer (int32) | да | Количество значений на странице. |
| sort_by | object (SupplyOrderListRequestSortByEnum) | да |  |
| sort_dir | object (SupplyOrderListRequestSortDirEnum) |  |  |

## Ответы

### 200 — Список заявок на поставку

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| last_id | string |  | Идентификатор последнего значения на странице. Чтобы получить следующие значения, укажите полученное значение в следующем запросе в параметре `last_id`. |
| order_ids | array<string> |  | Идентификаторы заявок на поставку. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
