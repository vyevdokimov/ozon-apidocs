---
spec: seller
path: /v1/warehouse/fbs/return-mile/check
method: POST
operation_id: WarehouseFbsReturnMileCheck
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/return-mile/check

**operationId:** `WarehouseFbsReturnMileCheck`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Проверить необходимость установки возвратной мили на склад**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseFbsReturnMileCheckRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| country_code | string | да | Код страны в формате ISO 2. |
| first_mile_type | object (v1WarehouseFbsReturnMileCheckRequestFirstMileTypeEnum) | да |  |
| is_kgt | boolean | да | Признак крупногабаритного товара. |
| warehouse_id | integer (int64) |  | Идентификатор склада. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| is_courier_return_mile_available | boolean |  | `true`, если нужно установить возвратную милю для вывоза курьером. |
| is_dropoff_return_mile_available | boolean |  | `true`, если нужно установить возвратную милю для вывоза из пункта выдачи. |
| should_set_return_mile | boolean |  | Признак, что необходимо установить возвратную милю. |
| unavailability_reasons | array<string> |  | Причины, по которым нельзя установить возвратную милю. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
