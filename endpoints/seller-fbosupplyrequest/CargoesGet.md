---
spec: seller
path: /v1/cargoes/get
method: POST
operation_id: CargoesGet
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/cargoes/get

**operationId:** `CargoesGet`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Получить информацию о грузоместах**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1CargoesGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_ids | array<string> | да | Список идентификаторов поставок в заявке. |

## Ответы

### 200 — Информация о грузоместах

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply | array<CargoesGetResponseSupply> |  | Информация о грузоместах. |
| supply[].bundle_id | string |  | Идентификатор товарного состава. |
| supply[].cargoes | array<SupplyCargoInfo> |  | Грузоместа. |
| supply[].cargoes | array<SupplyCargoInfo> |  | Грузоместа. |
| supply[].supply_id | integer (int64) |  | Идентификатор поставки. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
