---
spec: seller
path: /v1/delivery-method/list
method: POST
operation_id: WarehouseAPI_DeliveryMethodList
tags: [WarehouseAPI]
deprecated: false
---

# POST /v1/delivery-method/list

**operationId:** `WarehouseAPI_DeliveryMethodList`  
**Теги:** WarehouseAPI  
**Статус:** актуален

**Список методов доставки склада**

Метод устаревает и будет отключён 7 апреля 2026 года. Переключитесь на /v2/delivery-method/list .

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `warehouseDeliveryMethodListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.provider_id | integer (int64) |  | Идентификатор службы доставки. |
| filter.status | string |  | Статус метода доставки: - `NEW` — создан, - `EDITED` — редактируется, - `ACTIVE` — активный, - `DISABLED` — неактивный. |
| filter.warehouse_id | integer (int64) |  | Идентификатор склада. Можно получить с помощью метода [/v1/warehouse/list ](#operation/WarehouseAPI_WarehouseList). |
| limit | integer (int64) | да | Количество элементов в ответе. Максимум — 50, минимум — 1. |
| offset | integer (int64) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. |

## Ответы

### 200 — Список методов склада

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | Признак, что в запросе вернулась только часть методов доставки: - `true` — сделайте повторный запрос с новым параметром `offset` для получения остальных методов; - `false` — ответ содержит все методы доставки по запросу. |
| result | array<DeliveryMethodListResponseDeliveryMethod> |  | Результат запроса. |
| result[].company_id | integer (int64) |  | Идентификатор продавца. |
| result[].created_at | string (date-time) |  | Дата и время создания метода доставки. |
| result[].cutoff | string |  | Время, до которого продавцу нужно собрать заказ. |
| result[].id | integer (int64) |  | Идентификатор метода доставки. |
| result[].name | string |  | Название метода доставки. |
| result[].provider_id | integer (int64) |  | Идентификатор службы доставки. |
| result[].sla_cut_in | integer (int64) |  | Минимальное время на сборку заказа в минутах в соответствии с настройками склада. |
| result[].status | string |  | Статус метода доставки: - `NEW` — создан, - `EDITED` — редактируется, - `ACTIVE` — активный, - `DISABLED` — неактивный. |
| result[].template_id | integer (int64) |  | Идентификатор услуги по доставке заказа. |
| result[].updated_at | string (date-time) |  | Дата и время последнего обновления метода метода доставки. |
| result[].warehouse_id | integer (int64) |  | Идентификатор склада. |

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
