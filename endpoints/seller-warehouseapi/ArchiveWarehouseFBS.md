---
spec: seller
path: /v1/warehouse/archive
method: POST
operation_id: ArchiveWarehouseFBS
tags: [WarehouseAPI]
deprecated: false
---

# POST /v1/warehouse/archive

**operationId:** `ArchiveWarehouseFBS`  
**Теги:** WarehouseAPI  
**Статус:** актуален

**Перенести склад в архив**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ArchiveWarehouseFBSRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| reason | string | да | Причина переноса склада в архив. |
| return_point_id | integer (int64) |  | Идентификатор пункта возврата. Получите значение параметра методом [/v1/warehouse/fbs/update/return-point/list](#operation/WarehouseFBSUpdateReturnPointList). |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Склад перенесён в архив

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
