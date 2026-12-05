---
spec: seller
path: /v1/warehouse/unarchive
method: POST
operation_id: UnarchiveWarehouseFBS
tags: [WarehouseAPI]
deprecated: false
---

# POST /v1/warehouse/unarchive

**operationId:** `UnarchiveWarehouseFBS`  
**Теги:** WarehouseAPI  
**Статус:** актуален

**Перенести склад из архива**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1UnarchiveWarehouseFBSRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| return_point_id | integer (int64) |  | Идентификатор пункта возврата. Получите значение параметра методом [/v1/warehouse/fbs/update/return-point/list](#operation/WarehouseFBSUpdateReturnPointList). |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Склад перенесён из архива

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string |  | Идентификатор операции. Получите статус операции методом [/v1/warehouse/operation/status](#operation/GetWarehouseFBSOperationStatus). |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
