---
spec: seller
path: /v1/cargoes/supplies/get
method: POST
operation_id: CargoesSuppliesGet
tags: [FBOTransport]
deprecated: false
---

# POST /v1/cargoes/supplies/get

**operationId:** `CargoesSuppliesGet`  
**Теги:** FBOTransport  
**Статус:** актуален

**Получить информацию о грузоместах в поставках**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `cargoes.v1.CargoesSuppliesGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_ids | array<string> | да | Список идентификаторов поставок. |

## Ответы

### 200 — Информация о грузоместах в поставках

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| not_found_supply_ids | array<string> |  | Поставки, которые не удалось найти. |
| supplies_cargoes | array<cargoes.v1.CargoesSuppliesGetResponse.SuppliesCargoes> |  | Информация о грузоместах в поставках. |
| supplies_cargoes[].bundle_id | string |  | Идентификатор состава поставки. |
| supplies_cargoes[].cargoes_without_transport_cargoes | array<cargoes.v1.CargoesSuppliesGetResponse.SuppliesCargoes.CargoesWithoutTransportCargoes> |  | Грузоместа, которые не связаны с транспортными грузоместами. |
| supplies_cargoes[].cargoes_without_transport_cargoes | array<cargoes.v1.CargoesSuppliesGetResponse.SuppliesCargoes.CargoesWithoutTransportCargoes> |  | Грузоместа, которые не связаны с транспортными грузоместами. |
| supplies_cargoes[].supply_id | integer (int64) |  | Идентификатор поставки. |
| supplies_cargoes[].transport_cargoes | array<cargoes.v1.CargoesSuppliesGetResponse.SuppliesCargoes.TransportCargoes> |  | Список транспортных грузомест в поставке. |
| supplies_cargoes[].transport_cargoes | array<cargoes.v1.CargoesSuppliesGetResponse.SuppliesCargoes.TransportCargoes> |  | Список транспортных грузомест в поставке. |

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
