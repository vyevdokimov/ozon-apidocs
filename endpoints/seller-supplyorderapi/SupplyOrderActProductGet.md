---
spec: seller
path: /v1/supply-order/act/product/get
method: POST
operation_id: SupplyOrderActProductGet
tags: [SupplyOrderAPI]
deprecated: false
---

# POST /v1/supply-order/act/product/get

**operationId:** `SupplyOrderActProductGet`  
**Теги:** SupplyOrderAPI  
**Статус:** актуален

**Получить информацию о товарах в акте**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `supply_order.v1.SupplyOrderActProductGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_id | integer (int64) | да | Идентификатор поставки. |

## Ответы

### 200 — Информация о товарах в акте

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus_defects | array<supply_order.v1.SupplyOrderActProductGetResponse.SkusDefects> |  | Список товаров с браком. |
| skus_defects[].defect_reasons | array<string> |  | Причины брака. |
| skus_defects[].sku | integer (int64) |  | Идентификатор товара. |
| supply_acts | array<supply_order.v1.SupplyOrderActProductGetResponse.SupplyActs> |  | Список актов в поставке. |
| supply_acts[].act_id | integer (int64) |  | Идентификатор акта. |
| supply_acts[].items | array<supply_order.v1.SupplyOrderActProductGetResponse.SupplyActs.Items> |  | Список товаров в акте. |
| supply_acts[].items | array<supply_order.v1.SupplyOrderActProductGetResponse.SupplyActs.Items> |  | Список товаров в акте. |
| supply_acts[].type | object (supply_order.v1.SupplyOrderActProductGetResponse.SupplyActs.Type.Enum) |  |  |
| supply_acts[].unidentified_quantity | integer (int32) |  | Количество неопознанных излишков. |
| supply_id | integer (int64) |  | Идентификатор поставки. |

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
