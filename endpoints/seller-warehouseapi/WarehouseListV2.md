---
spec: seller
path: /v2/warehouse/list
method: POST
operation_id: WarehouseListV2
tags: [WarehouseAPI]
deprecated: false
---

# POST /v2/warehouse/list

**operationId:** `WarehouseListV2`  
**Теги:** WarehouseAPI  
**Статус:** актуален

**Список складов**

Метод возвращает список складов FBS и rFBS. Чтобы получить список складов FBO, используйте метод [/v1/warehouse/fbo/list](#operation/SupplyDraftAPI_DraftGetWarehouseFboList).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2WarehouseListV2Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| limit | integer | да | Количество значений в ответе. |
| cursor | string |  | Указатель для выборки следующих данных. |
| warehouse_ids | array<string> |  | Идентификаторы складов. |

## Ответы

### 200 — Список складов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| warehouses | array<WarehouseListV2ResponseWarehouse> |  | Список складов. |
| warehouses[].address_info.address | string |  | Адрес склада. |
| warehouses[].address_info.latitude | number (double) |  | Широта. |
| warehouses[].address_info.longitude | number (double) |  | Долгота. |
| warehouses[].address_info.utc | string |  | Часовой пояс. |
| warehouses[].carriage_label_type | object (WarehouseCarriageLabelTypeEnum) |  |  |
| warehouses[].courier_comment | string |  | Комментарий для курьера. |
| warehouses[].courier_phones | array<string> |  | Номера телефонов для связи с курьером. |
| warehouses[].created_at | string (date-time) |  | Дата и время создания склада. |
| warehouses[].cut_in_time | integer (int64) |  | Время на отгрузку в минутах. |
| warehouses[].first_mile.dropoff_point_id | string |  | Идентификатор drop-off пункта. |
| warehouses[].first_mile.first_mile_is_changing | boolean |  | Признак, что настройки склада обновляются. |
| warehouses[].first_mile.timeslot_from | string |  | Время начала таймслота. |
| warehouses[].first_mile.timeslot_id | integer (int64) |  | Идентификатор таймслота. |
| warehouses[].first_mile.timeslot_to | string |  | Время окончания таймслота. |
| warehouses[].first_mile.type | object (FirstMileTypeEnum) |  |  |
| warehouses[].has_entrusted_acceptance | boolean |  | Признак подключения доверительной приемки. |
| warehouses[].has_postings_limit | boolean |  | Признак наличия лимита минимального количества заказов. `true`, если лимит есть. |
| warehouses[].is_auto_assembly | boolean |  | Признак включённой автосборки. |
| warehouses[].is_comfort | boolean |  | Признак доставки comfort. Время доставки до покупателя от 60 минут. |
| warehouses[].is_express | boolean |  | Признак доставки express. Время доставки до покупателя не больше 60 минут. |
| warehouses[].is_kgt | boolean |  | Признак, что склад принимает крупногабаритные товары. |
| warehouses[].is_rfbs | boolean |  | Признак работы склада по схеме rFBS. |
| warehouses[].is_waybill_enabled | boolean |  | Признак включённой печати транспортной накладной. |
| warehouses[].min_postings_limit | integer (int32) |  | Минимальное количество заказов, которое можно привезти в одной поставке. |
| warehouses[].name | string |  | Название склада. |
| warehouses[].pause_at | string (date-time) |  | Дата, когда продавец поставил склад на паузу. Если значение `null`, склад активный. Только для rFBS-склада. |
| warehouses[].phone | string |  | Номер телефона склада. |
| warehouses[].postings_limit | integer (int32) |  | Лимит заказов. `-1`, если лимита нет. |
| warehouses[].sla_cut_in | integer (int64) |  | Минимальное время на сборку заказа в минутах. |
| warehouses[].status | string |  | Статус склада. |
| warehouses[].timetable.timetable_from | string (date-time) |  | Дата начала работы склада. |
| warehouses[].timetable.timetable_to | string (date-time) |  | Дата окончания работы склада. |
| warehouses[].timetable.working_hours | array<TimetableWorkingHours> |  | Часы работы склада. |
| warehouses[].updated_at | string (date-time) |  | Дата и время последнего обновления данных склада. |
| warehouses[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| warehouses[].warehouse_type | string |  | Тип склада. |
| warehouses[].with_item_list | boolean |  | Признак включённой печати листа подбора. |
| warehouses[].working_days | array<WarehouseWorkingDaysEnum> |  | Рабочие дни склада: - `UNSPECIFIED` — значение не определено; - `MONDAY` — понедельник; - `TUESDAY` — вторник; - `WEDNESDAY` — среда; - `THURSDAY` — четверг; - `FRIDAY` — пятница; - `SATURDAY` — суббота; - `SUNDAY` — воскресенье. |
| warehouses[].working_days | array<WarehouseWorkingDaysEnum> |  | Рабочие дни склада: - `UNSPECIFIED` — значение не определено; - `MONDAY` — понедельник; - `TUESDAY` — вторник; - `WEDNESDAY` — среда; - `THURSDAY` — четверг; - `FRIDAY` — пятница; - `SATURDAY` — суббота; - `SUNDAY` — воскресенье. |
| has_next | boolean |  | `true`, если в ответе вернулись не все значения. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
