---
spec: seller
path: /v2/analytics/stock_on_warehouses
method: POST
operation_id: AnalyticsAPI_AnalyticsGetStockOnWarehousesV2
tags: [AnalyticsAPI]
deprecated: true
---

# POST /v2/analytics/stock_on_warehouses

**operationId:** `AnalyticsAPI_AnalyticsGetStockOnWarehousesV2`  
**Теги:** AnalyticsAPI  
**Статус:** устарел (deprecated)

**Отчёт по остаткам и товарам**

28 декабря 2026 года отключим метод. Переключитесь на /v1/analytics/stocks . Метод для получения отчёта по остаткам и товарам в перемещении по складам Ozon. Отличается от отчёта в разделе Аналитика → Отчёты → Отчёт по остаткам и товарам в пути на склады Ozon в личном кабинете.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `analyticsStockOnWarehouseRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| limit | integer (int64) | да | Количество ответов на странице. По умолчанию — 100. |
| offset | integer (int64) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. |
| warehouse_type | object (AnalyticsGetStockOnWarehousesRequestWarehouseType) |  |  |

## Ответы

### 200 — Отчёт по остаткам и товарам

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.rows | array<analyticsStockOnWarehouseResultRows> |  | Информация о товарах и остатках. |
| result.rows[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| result.rows[].item_code | string |  | Идентификатор товара в системе продавца — артикул. |
| result.rows[].item_name | string |  | Название товара в системе Ozon. |
| result.rows[].free_to_sell_amount | integer (int64) |  | Количество товара, доступное к продаже на Ozon. |
| result.rows[].promised_amount | integer (int64) |  | Количество товара, указанное в подтверждённых будущих поставках. |
| result.rows[].reserved_amount | integer (int64) |  | Количество товара, зарезервированное для покупки, возврата и перевозки между складами. |
| result.rows[].warehouse_name | string |  | Название склада, где находится товар. |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
