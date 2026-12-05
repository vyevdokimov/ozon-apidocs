---
spec: seller
path: /v1/warehouse/ozon/list
method: POST
operation_id: WarehouseOZONList
tags: [FBOWarehouse]
deprecated: false
---

# POST /v1/warehouse/ozon/list

**operationId:** `WarehouseOZONList`  
**Теги:** FBOWarehouse  
**Статус:** актуален

**Получить список складов Ozon**

Возвращает список складов Ozon, которые работают по схемам FBO и FBO Fresh, и возвратных складов.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseOZONListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| warehouse_types | array<v1WarehouseOZONListRequestWarehouseTypeEnum> |  | Тип склада Ozon: - `FULL_FILLMENT` — фулфилмент; - `FULL_FILLMENT_RETURNS` — склад возвратов; - `FULL_FILLMENT_DEFECT` — склад брака; - `EXPRESS_DARK_STORE` — фреш; - `CROSS_DOCK` — кросс-док; - `SORTING_CENTER` — сортировочный центр; - `PHARMACY` — склад аптеки; - `DISTRIBUTION_CENTER` — распределительный центр; - `ORDERS_RECEIVING_POINT` — пункты приёма заказов; - `OUTSOURCE_FF` — аутсорс-склады; - `B2B` — B2B-склад; - `EXTERNAL_FF` — склады партнёров. |
| warehouse_types | array<v1WarehouseOZONListRequestWarehouseTypeEnum> |  | Тип склада Ozon: - `FULL_FILLMENT` — фулфилмент; - `FULL_FILLMENT_RETURNS` — склад возвратов; - `FULL_FILLMENT_DEFECT` — склад брака; - `EXPRESS_DARK_STORE` — фреш; - `CROSS_DOCK` — кросс-док; - `SORTING_CENTER` — сортировочный центр; - `PHARMACY` — склад аптеки; - `DISTRIBUTION_CENTER` — распределительный центр; - `ORDERS_RECEIVING_POINT` — пункты приёма заказов; - `OUTSOURCE_FF` — аутсорс-склады; - `B2B` — B2B-склад; - `EXTERNAL_FF` — склады партнёров. |

## Ответы

### 200 — Список складов Ozon

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| warehouses | array<v1WarehouseOZONListResponseWarehouse> |  | Список складов. |
| warehouses[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| warehouses[].name | string |  | Название склада. |
| warehouses[].short_name | string |  | Короткое название склада. |
| warehouses[].address | string |  | Адрес склада. |
| warehouses[].timezone | string |  | Часовой пояс склада. |
| warehouses[].is_active | boolean |  | `true`, если склад активный. |
| warehouses[].warehouse_type | object (WarehouseOZONListResponseWarehouseWarehouseTypeEnum) |  |  |
| warehouses[].country_iso_numeric | integer (int32) |  | Код страны в формате ISO 3166-1 numeric. |
| warehouses[].is_cross_dock | boolean |  | `true`, если тип склада — кросс-док. |
| warehouses[].is_distribution_center | boolean |  | `true`, если тип склада — распределительный центр. |
| warehouses[].is_edo | boolean |  | `true`, если склад работает с электронным документооборотом. |
| warehouses[].is_express | boolean |  | `true`, если тип склада — фреш. |
| warehouses[].is_for_supply | boolean |  | `true`, если склад доступен для создания поставки. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
