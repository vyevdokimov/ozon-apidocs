---
spec: seller
path: /v2/draft/timeslot/info
method: POST
operation_id: DraftTimeslotInfo
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v2/draft/timeslot/info

**operationId:** `DraftTimeslotInfo`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Получить список доступных таймслотов**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2DraftTimeslotInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_from | string | да | Дата начала периода доступных таймслотов. |
| date_to | string | да | Дата окончания периода доступных таймслотов. Максимальный период — 28 дней с текущей даты. |
| draft_id | integer (int64) | да | Идентификатор черновика из метода [/v2/draft/create/info](#operation/DraftCreateInfo). |
| supply_type | string | да | Тип поставки: - `CROSSDOCK` — кросс-докинг; - `DIRECT` — прямая; - `MULTI_CLUSTER` — для нескольких кластеров. |
| selected_cluster_warehouses | array<v2DraftTimeslotInfoRequestSelectedClusterWarehouse> | да | Информация о кластере и складах в нём. Можно передать один кластер для кросс-докинговой и прямой поставки или список всех кластеров для поставки в несколько кластеров. |
| selected_cluster_warehouses[].macrolocal_cluster_id | integer (int64) |  | Идентификатор кластера размещения. |
| selected_cluster_warehouses[].storage_warehouse_id | integer (int64) |  | Идентификатор склада хранения. Только для поставок с типом `DIRECT`. |

## Ответы

### 200 — Список таймслотов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reason | object (v2DraftTimeslotInfoResponseErrorReasonEnum) |  |  |
| result.drop_off_warehouse_timeslots.current_time_in_timezone | string |  | Текущее время в часовом поясе склада. |
| result.drop_off_warehouse_timeslots.days | array<DropOffWarehouseTimeslotsDay> |  | Таймслоты по датам. |
| result.drop_off_warehouse_timeslots.days | array<DropOffWarehouseTimeslotsDay> |  | Таймслоты по датам. |
| result.drop_off_warehouse_timeslots.warehouse_timezone | string |  | Часовой пояс склада. |
| result.requested_date_from | string |  | Дата начала периода. |
| result.requested_date_to | string |  | Дата окончания периода. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
