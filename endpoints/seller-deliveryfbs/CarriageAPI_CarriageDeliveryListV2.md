---
spec: seller
path: /v2/carriage/delivery/list
method: POST
operation_id: CarriageAPI_CarriageDeliveryListV2
tags: [DeliveryFBS]
deprecated: false
---

# POST /v2/carriage/delivery/list

**operationId:** `CarriageAPI_CarriageDeliveryListV2`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Список методов доставки и отгрузок**

Метод не возвращает информацию по методам доставки, у которых нет отправлений.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2CarriageDeliveryListV2Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.delivery_method_id | integer (int64) |  | Идентификатор метода доставки. Для realFBS-складов получите его с помощью метода [/v2/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodListV2). Для FBS-складов используйте значение параметра `warehouse_id`. Его можно получить с помощью метода [/v2/warehouse/list](#operation/WarehouseListV2). |
| filter.departure_date | string |  | Дата отгрузки. По умолчанию — текущая дата. |
| limit | integer (int64) | да | Количество значений на странице. |

## Ответы

### 200 — Список методов и отгрузок

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| has_next | boolean |  | `true`, если в ответе вернулись не все методы доставки. |
| methods | array<CarriageDeliveryListV2ResponseDeliveryMethod> |  | Список методов доставки. |
| methods[].carriage_postings_count | integer (int32) |  | Количество отправлений во всех отгрузках. |
| methods[].carriages | array<DeliveryMethodCarriage> |  | Список отгрузок. |
| methods[].carriages | array<DeliveryMethodCarriage> |  | Список отгрузок. |
| methods[].cut_in | string |  | Время начала сборки и часовой пояс времени склада. |
| methods[].cutoff_at | string |  | Дата и время, до которых нужно собрать отправление. |
| methods[].delivery_method_id | integer (int64) |  | Идентификатор метода доставки. |
| methods[].delivery_method_name | string |  | Название метода доставки. |
| methods[].delivery_method_status | string |  | Статус метода доставки. |
| methods[].departure_date | string |  | Дата отгрузки. |
| methods[].dropoff_address | string |  | Адрес точки отгрузки. |
| methods[].dropoff_change_availability | string |  | Статус возможности смены точки отгрузки. |
| methods[].dropoff_point_id | integer (int64) |  | Идентификатор точки отгрузки. |
| methods[].dropoff_point_type | string |  | Способ отгрузки. |
| methods[].errors | array<DeliveryMethodError> |  | Список ошибок, которые возникли при обработке запроса. |
| methods[].errors | array<DeliveryMethodError> |  | Список ошибок, которые возникли при обработке запроса. |
| methods[].first_mile_changing | boolean |  | `true`, если точка отгрузки изменилась. |
| methods[].first_mile_type | string |  | Тип первой мили. |
| methods[].has_entrusted_acceptance | boolean |  | `true`, если на складе включена доверительная приёмка. |
| methods[].integration_type | string |  | Тип интеграции со службой доставки. |
| methods[].is_optional_carriage | boolean |  | `true`, если отгрузка не обязательна. |
| methods[].is_presort | boolean |  | `true`, если отгрузка с предсортировкой. |
| methods[].is_rfbs | boolean |  | `true`, если склад работает по схеме rFBS. |
| methods[].mandatory_packaged_count | integer (int32) |  | Количество собранных обязательных отправлений. |
| methods[].mandatory_postings_count | integer (int32) |  | Количество отправлений, которые нужно собрать. |
| methods[].optional_packaged_count | integer (int32) |  | Количество собранных необязательных отправлений. |
| methods[].recommended_time_local | string |  | Рекомендуемое местное время отгрузки в пункт приёма заказов. |
| methods[].recommended_time_utc_offset_in_minutes | integer (int32) |  | Смещение часового пояса рекомендуемого времени отгрузки от UTC-0 в минутах. |
| methods[].timeslot_from | string |  | Начало таймслота в точке отгрузки. |
| methods[].timeslot_to | string |  | Окончание таймслота в точке отгрузки. |
| methods[].tpl_provider_icon_url | string |  | Ссылка на иконку службы доставки. |
| methods[].tpl_provider_name | string |  | Название службы доставки. |
| methods[].warehouse_city | string |  | Город склада. |
| methods[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| methods[].warehouse_name | string |  | Название склада. |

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
