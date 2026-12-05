---
spec: seller
path: /v2/cargoes/get
method: POST
operation_id: CargoesGetV2
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v2/cargoes/get

**operationId:** `CargoesGetV2`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Получить информацию о грузоместах**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `cargoes.v2.CargoesGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supplies | array<cargoes.v2.CargoesGetRequest.Supplies> | да | Информация о поставках. |
| supplies[].cargo_ids | array<string> | да | Идентификаторы грузомест. |
| supplies[].supply_id | integer (int64) | да | Идентификатор поставки. |

## Ответы

### 200 — Информация о грузоместах

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supplies | array<cargoes.v2.CargoesGetResponse.Supplies> |  | Информация о грузоместах и транспортных грузоместах. |
| supplies[].bundle_id | string |  | Идентификатор товарного состава. |
| supplies[].cargoes | array<cargoes.v2.CargoesGetResponse.Supplies.Cargoes> |  | Грузоместа. |
| supplies[].cargoes | array<cargoes.v2.CargoesGetResponse.Supplies.Cargoes> |  | Грузоместа. |
| supplies[].cargoes_bundle_id | string |  | Товарный состав грузомест. |
| supplies[].limits.max_box_count | integer (int32) |  | Максимальное количество коробок. |
| supplies[].limits.max_box_sku_count | integer (int32) |  | Максимальное количество товаров в коробке. |
| supplies[].limits.max_pallet_count | integer (int32) |  | Максимальное количество палет. |
| supplies[].limits.max_transport_pallet_count | integer (int32) |  | Максимальное количество транспортных грузомест. |
| supplies[].supply_id | integer (int64) |  | Идентификатор поставки. |
| supplies[].transport_cargoes | array<cargoes.v2.CargoesGetResponse.Supplies.TransportCargoes> |  | Информация о транспортных грузоместах. |
| supplies[].transport_cargoes | array<cargoes.v2.CargoesGetResponse.Supplies.TransportCargoes> |  | Информация о транспортных грузоместах. |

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
