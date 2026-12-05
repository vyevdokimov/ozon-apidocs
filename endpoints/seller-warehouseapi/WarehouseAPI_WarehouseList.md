---
spec: seller
path: /v1/warehouse/list
method: POST
operation_id: WarehouseAPI_WarehouseList
tags: [WarehouseAPI]
deprecated: false
---

# POST /v1/warehouse/list

**operationId:** `WarehouseAPI_WarehouseList`  
**Теги:** WarehouseAPI  
**Статус:** актуален

**Список складов**

Метод устаревает и будет отключён 7 апреля 2026 года. Переключитесь на /v2/warehouse/list . Возвращает список складов FBS и rFBS. Чтобы получить список складов FBO, используйте метод [/v1/cluster/list](#operation/SupplyDraftAPI_DraftClusterList). Метод можно использовать 1 раз в минуту.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| limit | integer (int64) | да | Количество значений в ответе. |
| offset | integer (int64) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. |
| with.able_to_set_price | boolean |  | `true`, чтобы добавить в ответ информацию о возможности установить цену. |

## Ответы

### 200 — Список складов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<WarehouseListResponseWarehouse> |  | Список складов. |
| result[].has_entrusted_acceptance | boolean |  | Признак доверительной приёмки. `true`, если доверительная приёмка включена на складе. |
| result[].is_rfbs | boolean |  | Признак работы склада по схеме rFBS: - `true` — склад работает по схеме rFBS; - `false` — не работает по схеме rFBS. |
| result[].name | string |  | Название склада. |
| result[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| result[].can_print_act_in_advance | boolean |  | Возможность печати акта приёма-передачи заранее. `true`, если печатать заранее возможно. |
| result[].first_mile_type.dropoff_point_id | string |  | Идентификатор DropOff-точки. |
| result[].first_mile_type.dropoff_timeslot_id | integer (int64) |  | Идентификатор временного слота для DropOff. |
| result[].first_mile_type.first_mile_is_changing | boolean |  | Признак, что настройки склада обновляются. |
| result[].first_mile_type.first_mile_type | string |  | Тип первой мили — `DropOff` или `Pickup`. |
| result[].has_postings_limit | boolean |  | Признак наличия лимита минимального количества заказов. `true`, если лимит есть. |
| result[].is_karantin | boolean |  | Признак, что склад не работает из-за карантина. |
| result[].is_kgt | boolean |  | Признак, что склад принимает крупногабаритные товары. |
| result[].is_economy | boolean |  | `true`, если склад работает с эконом-товарами. |
| result[].is_able_to_set_price | boolean |  | `true`, если можно установить цену. |
| result[].is_presorted | boolean |  | `true`, если отгрузка с предсортировкой. |
| result[].is_timetable_editable | boolean |  | Признак, что можно менять расписание работы складов. |
| result[].min_postings_limit | integer (int32) |  | Минимальное значение лимита — количество заказов, которые можно привезти в одной поставке. |
| result[].postings_limit | integer (int32) |  | Значение лимита. `-1`, если лимита нет. |
| result[].min_working_days | integer (int64) |  | Количество рабочих дней склада. |
| result[].status | string |  | Статус склада. Соответствие статусов склада со статусами с личном кабинете: \| Статус Seller&nbsp;API \| Статус в личном кабинете \| \|---\|---\| \| `new` \| Активируется \| \| `created` \| Активный \| \| `disabled` \| В архиве \| \| `blocked` \| Заблокирован \| \| `disabled_due_to_limit` \| На паузе \| \| `error` \| Ошибка \| |
| result[].working_days | array<string> |  | Рабочие дни склада. |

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
