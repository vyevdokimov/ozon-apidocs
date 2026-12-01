---
spec: seller
path: /v3/supply-order/get
method: POST
operation_id: SupplyOrderGet
tags: [FBO]
deprecated: false
---

# POST /v3/supply-order/get

**operationId:** `SupplyOrderGet`  
**Теги:** FBO  
**Статус:** актуален

**Информация о заявке на поставку**

Учитываются заявки с поставкой на конкретный склад и через [виртуальный распределительный центр (вРЦ)](https://seller-edu.ozon.ru/fbo/scheme-of-work/about#чем-отличаются-процессы-при-заявках-через-врц-и-напрямую-на-склад). Вы можете отправить не больше 1800 запросов в час.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v3SupplyOrderGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_ids | array<string> | да | Идентификаторы заявок на поставку. |

## Ответы

### 200 — Информация о заявке

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| orders | array<SupplyOrderGetResponseOrder> |  | Список заявок на поставку. |
| orders[].created_date | string (date-time) |  | Дата создания заявки на поставку. |
| orders[].data_filling_deadline_utc | string (date-time) |  | Время в секундах, оставшееся на заполнение данных по поставке. Только для заявок с вРЦ. |
| orders[].dropoff_warehouse.address | string |  | Адрес пункта отгрузки. |
| orders[].dropoff_warehouse.name | string |  | Название пункта отгрузки. |
| orders[].dropoff_warehouse.warehouse_id | integer (int64) |  | Идентификатор пункта отгрузки. |
| orders[].order_id | integer (int64) |  | Идентификатор заявки на поставку. |
| orders[].order_number | string |  | Номер заявки на поставку. |
| orders[].order_tags.is_econom | boolean |  | `true`, если заявка на поставку относится к товарам «Суперэконом». |
| orders[].order_tags.is_pickup | boolean |  | `true`, если доступна отгрузка курьером. |
| orders[].order_tags.is_quant | boolean |  | Признак, что в поставке есть кванты. |
| orders[].order_tags.is_super_fbo | boolean |  | `true`, если продавец подключён к Super-поставкам. |
| orders[].order_tags.is_virtual | boolean |  | `true`, если заявка на поставку виртуальная. |
| orders[].order_tags.original_supply_id | integer (int64) |  | Идентификатор исходной поставки. |
| orders[].order_tags.product_super_fbo | boolean |  | `true`, если заявка на поставку относится к Super-товарам. |
| orders[].order_tags.seller_warehouse_id | integer (int64) |  | Идентификатор склада продавца. |
| orders[].state | object (OrderOrderStateEnum) |  |  |
| orders[].state_updated_date | string (date-time) |  | Дата обновления статуса заявки на поставку. |
| orders[].supplies | array<OrderSupply> |  | Информация о поставках. |
| orders[].supplies | array<OrderSupply> |  | Информация о поставках. |
| orders[].timeslot.timeslot | object (TimeslotTZTimeslot) |  |  |
| orders[].timeslot.timezone_info | object (TimeslotTZTimezoneInfo) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
