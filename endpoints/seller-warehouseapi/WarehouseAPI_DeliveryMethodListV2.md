---
spec: seller
path: /v2/delivery-method/list
method: POST
operation_id: WarehouseAPI_DeliveryMethodListV2
tags: [WarehouseAPI]
deprecated: false
---

# POST /v2/delivery-method/list

**operationId:** `WarehouseAPI_DeliveryMethodListV2`  
**Теги:** WarehouseAPI  
**Статус:** актуален

**Список методов доставки realFBS-склада**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2DeliveryMethodListV2Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.delivery_method_ids | array<string> |  | Идентификаторы методов доставки. |
| filter.provider_ids | array<string> |  | Идентификаторы служб доставки. |
| filter.status | array<FilterStatusEnum> |  | Статус метода доставки: - `NEW` — создан, - `EDITED` — редактируется, - `ACTIVE` — активный, - `DISABLED` — неактивный, - `WAITING` — на проверке, - `BROKEN` — с ошибкой. |
| filter.status | array<FilterStatusEnum> |  | Статус метода доставки: - `NEW` — создан, - `EDITED` — редактируется, - `ACTIVE` — активный, - `DISABLED` — неактивный, - `WAITING` — на проверке, - `BROKEN` — с ошибкой. |
| filter.warehouse_ids | array<string> |  | Идентификаторы складов. Получите с помощью метода [/v2/warehouse/list](#operation/WarehouseListV2). |
| limit | integer (int64) | да | Количество значений в ответе. |
| sort_dir | object (DeliveryMethodListV2RequestSortDirEnum) |  |  |

## Ответы

### 200 — Список методов склада

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| has_next | boolean |  | `true`, если в ответе вернули не все методы доставки. |
| delivery_methods | array<DeliveryMethodListV2ResponseDeliveryMethod> |  | Методы доставки. |
| delivery_methods[].created_at | string (date-time) |  | Дата создания метода доставки. |
| delivery_methods[].cutoff | string |  | Время, до которого продавцу нужно собрать заказ. |
| delivery_methods[].id | integer (int64) |  | Идентификатор метода доставки. |
| delivery_methods[].is_express | boolean |  | `true`, если доступна быстрая доставка Ozon Express. |
| delivery_methods[].name | string |  | Название метода доставки. |
| delivery_methods[].provider_id | integer (int64) |  | Идентификатор службы доставки. |
| delivery_methods[].sla_cut_in | integer (int64) |  | Минимальное время на сборку заказа в минутах в соответствии с настройками склада. |
| delivery_methods[].status | string |  | Статус метода доставки: - `NEW` — создан, - `EDITED` — редактируется, - `ACTIVE` — активный, - `DISABLED` — неактивный, - `WAITING` — на проверке, - `BROKEN` — с ошибкой. |
| delivery_methods[].template_id | integer (int64) |  | Идентификатор услуги по доставке заказа. |
| delivery_methods[].tpl_dropoff_point.address | string |  | Адрес drop-off пункта. |
| delivery_methods[].tpl_dropoff_point.address_coordinates | object (warehouse.v2.DeliveryMethodListV2Response.DeliveryMethod.TPLDropOffPoint.AddressCoordinates) |  |  |
| delivery_methods[].tpl_dropoff_point.code | string |  | Код drop-off пункта в системе транспортной компании. |
| delivery_methods[].tpl_dropoff_point.name | string |  | Название drop-off пункта. |
| delivery_methods[].tpl_integration_type | string |  | Тип интеграции со службой доставки: - `aggregator` — доставка внешней службой, Ozon регистрирует заказ; - `3pl_tracking` — доставка внешней службой, продавец регистрирует заказ; - `non_integrated` — доставка силами продавца; - `hybrid` — гибридная интеграция. |
| delivery_methods[].updated_at | string (date-time) |  | Дата и время последнего обновления метода метода доставки. |
| delivery_methods[].warehouse_id | integer (int64) |  | Идентификатор склада. |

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
