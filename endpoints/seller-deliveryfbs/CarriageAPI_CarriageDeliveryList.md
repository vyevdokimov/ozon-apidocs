---
spec: seller
path: /v1/carriage/delivery/list
method: POST
operation_id: CarriageAPI_CarriageDeliveryList
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/carriage/delivery/list

**operationId:** `CarriageAPI_CarriageDeliveryList`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Список методов доставки и отгрузок**

Метод не возвращает информацию по методам доставки, у которых нет отправлений. Используйте метод, чтобы получить список созданных отгрузок для метода доставки и их статусы. 20 марта 2026 года отключим метод. Переключитесь на /v2/carriage/delivery/list .

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1CarriageDeliveryListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| delivery_method_id | integer (int64) |  | Идентификатор метода доставки. |
| departure_date | string (date-time) |  | Дата отгрузки. По умолчанию — текущая дата. |

## Ответы

### 200 — Список методов и отгрузок

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result[].assembly_list_availability | boolean |  | `true`, если доступен лист подбора. |
| result[].can_create_another_carriage | boolean |  | `true`, если можно создать ещё одну перевозку. |
| result[].carriage_postings_count | integer (int32) |  | Количество отправлений в перевозке. |
| result[].carriage_quantum_count | integer (int32) |  | Количество квантов в перевозке. |
| result[].carriages | array<v1CarriageDeliveryListResponseResultCarriages> |  | Список перевозок. |
| result[].carriages | array<v1CarriageDeliveryListResponseResultCarriages> |  | Список перевозок. |
| result[].cut_in | string (date-time) |  | Время начала сборки и часовой пояс времени склада. |
| result[].delivery_method_id | integer |  | Идентификатор метода доставки. |
| result[].delivery_method_name | string |  | Название метода доставки. |
| result[].delivery_method_status | string |  | Статус метода доставки. |
| result[].departure_date | string (date-time) |  | Дата отгрузки. |
| result[].dropoff_address | string |  | Адрес точки отгрузки. |
| result[].dropoff_change_availability | string |  | Статус возможности смены точки отгрузки. |
| result[].dropoff_point_id | integer (int64) |  | Идентификатор точки отгрузки. |
| result[].dropoff_point_type | string |  | Способ отгрузки. |
| result[].errors | array<v1CarriageDeliveryListResponseResultErrors> |  | Массив ошибок, которые возникли при обработке запроса. |
| result[].errors | array<v1CarriageDeliveryListResponseResultErrors> |  | Массив ошибок, которые возникли при обработке запроса. |
| result[].first_mile_changing | boolean |  | `true`, если точка отгрузки изменилась. |
| result[].first_mile_type | string |  | Тип первой мили. |
| result[].has_entrusted_acceptance | boolean |  | Признак доверительной приёмки. `true`, если доверительная приёмка включена на складе. |
| result[].integration_type | string |  | Тип интеграции со службой доставки. |
| result[].is_presort | boolean |  | `true`, если отгрузка с предсортировкой. |
| result[].is_rfbs | boolean |  | `true`, если склад работает по схеме rFBS. |
| result[].recommended_time_local | string |  | Рекомендуемое местное время отгрузки в пункт приёма заказов. |
| result[].recommended_time_utc_offset_in_minutes | number (int32) |  | Смещение часового пояса рекомендуемого времени отгрузки от UTC-0 в минутах. |
| result[].cutoff_at | string (date-time) |  | Дата и время, до которых нужно собрать отправление. |
| result[].mandatory_packaged_count | integer (int32) |  | Количество «обязательных» собранных отправлений. |
| result[].mandatory_packaged_quantum_count | integer (int32) |  | Количество «обязательных» собранных квантов. |
| result[].mandatory_postings_count | integer (int32) |  | Количество отправлений, которые нужно собрать. |
| result[].mandatory_quantum_count | integer (int32) |  | Количество квантов, которые нужно собрать. |
| result[].optional_packaged_count | integer (int32) |  | Количество собранных «необязательных» отправлений. |
| result[].postings_for_another_carriage_count | integer (int32) |  | Количество отправлений, которые могут попасть в следующую перевозку. |
| result[].quantum_for_another_carriage_count | integer (int32) |  | Количество квантов, которые могут попасть в следующую перевозку. |
| result[].timeslot_from | string (date-time) |  | Начало таймслота в точке отгрузки. |
| result[].timeslot_to | string (date-time) |  | Окончание таймслота в точке отгрузки. |
| result[].tpl_provider_icon_url | string |  | Ссылка на иконку службы доставки. |
| result[].tpl_provider_name | string |  | Название службы доставки. |
| result[].warehouse_city | string |  | Город склада. |
| result[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| result[].warehouse_name | string |  | Название склада. |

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
