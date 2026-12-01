---
spec: seller
path: /v1/warehouse/fbo/list
method: POST
operation_id: SupplyDraftAPI_DraftGetWarehouseFboList
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/warehouse/fbo/list

**operationId:** `SupplyDraftAPI_DraftGetWarehouseFboList`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Поиск точек для отгрузки поставки**

Используйте метод, чтобы найти точки отгрузки для кросс-докинга и прямых поставок. Вы можете посмотреть адреса всех точек на карте и в виде таблицы в [Базе знаний](https://seller-edu.ozon.ru/fbo/warehouses/adresa-skladov-fbo).

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1DraftGetWarehouseFboListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter_by_supply_type | array<v1CreateType> | да | Тип поставки: - `CREATE_TYPE_CROSSDOCK` — кросс-докинг, - `CREATE_TYPE_DIRECT` — прямая. |
| filter_by_supply_type | array<v1CreateType> |  | Тип поставки: - `CREATE_TYPE_CROSSDOCK` — кросс-докинг, - `CREATE_TYPE_DIRECT` — прямая. |
| search | string | да | Поиск по названию склада. Для поиска пунктов выдачи заказов укажите полное название. |

## Ответы

### 200 — Информация о складах

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| search | array<DraftGetWarehouseFboListResponseSearch> |  | Результат поиска складов. |
| search[].address | string |  | Адрес склада. |
| search[].coordinates.latitude | number (double) |  | Широта. |
| search[].coordinates.longitude | number (double) |  | Долгота. |
| search[].name | string |  | Название склада. |
| search[].warehouse_id | integer (int64) |  | Идентификатор склада, пункта выдачи заказов или сортировочного центра. |
| search[].warehouse_type | object (DraftGetWarehouseFboListResponseWarehouseType) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
