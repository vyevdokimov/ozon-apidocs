---
spec: seller
path: /v1/warehouse/operation/status
method: POST
operation_id: GetWarehouseFBSOperationStatus
tags: [WarehouseAPI]
deprecated: false
---

# POST /v1/warehouse/operation/status

**operationId:** `GetWarehouseFBSOperationStatus`  
**Теги:** WarehouseAPI  
**Статус:** актуален

**Получить статус операции**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetWarehouseFBSOperationStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string | да | Идентификатор операции. |

## Ответы

### 200 — Статус операции

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error.code | string |  | Код ошибки. |
| error.message | string |  | Описание ошибки. |
| result.entity_id | integer (int64) |  | Идентификатор обрабатываемой сущности. Если операция `CREATE_FBS_WAREHOUSE`, вернётся идентификатор склада. |
| status | object (GetWarehouseFBSOperationStatusResponseStatusEnum) |  |  |
| type | object (GetWarehouseFBSOperationStatusResponseTypeEnum) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
