---
spec: seller
path: /v1/warehouse/warehouses-with-invalid-products
method: POST
operation_id: WarehouseWithInvalidProducts
tags: [WarehouseAPI]
deprecated: false
---

# POST /v1/warehouse/warehouses-with-invalid-products

**operationId:** `WarehouseWithInvalidProducts`  
**Теги:** WarehouseAPI  
**Статус:** актуален

**Получить список складов с ограниченными для доставки товарами**

Возвращает идентификаторы складов, на которых находятся товары с ограничениями. Такие товары недоступны для доставки со склада.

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
| warehouse_ids | array<string> |  | Список идентификаторов складов, у которых есть хотя бы 1 товар, который недоступен для доставки со склада. Чтобы получить список товаров с ограничениями, используйте метод [/v1/warehouse/invalid-products/get](#operation/WarehouseInvalidProductsGet). |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
