---
spec: seller
path: /v1/supplier/available_warehouses
method: GET
operation_id: SupplierAPI_SupplierAvailableWarehouses
tags: [FBO]
deprecated: false
---

# GET /v1/supplier/available_warehouses

**operationId:** `SupplierAPI_SupplierAvailableWarehouses`  
**Теги:** FBO  
**Статус:** актуален

**Загруженность складов Ozon**

Метод возвращает список активных складов Ozon с информацией об их средней загруженности на ближайшее время.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Информация о загруженности складов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<SupplierAvailableWarehousesResponseResult> |  | Результат работы метода. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
