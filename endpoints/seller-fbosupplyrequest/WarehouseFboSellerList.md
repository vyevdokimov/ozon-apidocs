---
spec: seller
path: /v1/warehouse/fbo/seller/list
method: POST
operation_id: WarehouseFboSellerList
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/warehouse/fbo/seller/list

**operationId:** `WarehouseFboSellerList`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Получить список складов продавца**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Список складов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| warehouses | array<v1WarehouseFboSellerListResponseWarehouse> |  | Список складов продавца. |
| warehouses[].address.address | string |  | Адрес. |
| warehouses[].address.city | string |  | Город. |
| warehouses[].address.coordinates | object (WarehouseAddressCoordinates) |  |  |
| warehouses[].address.country_code | string |  | Код страны в формате ISO 2. |
| warehouses[].address.macrolocal_cluster_id | integer (int64) |  | Идентификатор кластера размещения. |
| warehouses[].address.region | string |  | Регион. |
| warehouses[].address.timezone | string |  | Часовой пояс. |
| warehouses[].contacts.phone_numbers | array<string> |  | Номера телефонов. |
| warehouses[].courier_comment | string |  | Комментарий для курьера. |
| warehouses[].is_active | boolean |  | `true`, если склад активный. |
| warehouses[].is_pickup | boolean |  | `true`, если доступна отгрузка курьером. |
| warehouses[].seller_warehouse_id | integer (int64) |  | Идентификатор склада продавца. |
| warehouses[].seller_warehouse_name | string |  | Название склада продавца. |
| warehouses[].working_days | array<WarehouseWorkingDay> |  | Рабочие дни склада продавца. |
| warehouses[].working_days | array<WarehouseWorkingDay> |  | Рабочие дни склада продавца. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
