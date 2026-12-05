---
spec: seller
path: /v1/returns/company/fbs/info
method: POST
operation_id: returnsCompanyFBSInfo
tags: [ReturnAPI]
deprecated: false
---

# POST /v1/returns/company/fbs/info

**operationId:** `returnsCompanyFBSInfo`  
**Теги:** ReturnAPI  
**Статус:** актуален

**Количество возвратов FBS**

Метод для получения информации о возвратах FBS и их количестве.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ReturnsCompanyFbsInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.place_id | integer (int64) |  | Фильтр по идентификатору drop-off пункта. |
| pagination.last_id | integer (int64) |  | Идентификатор последнего drop-off пункта на странице. Для первого запроса оставьте это поле пустым. Чтобы получить следующие значения, укажите `id` последнего drop-off пункта из ответа предыдущего запроса. |
| pagination.limit | integer (int32) | да | Количество drop-off пунктов на странице. Максимум — 500. |

## Ответы

### 200 — Количество возвратов FBS

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| drop_off_points | array<ReturnsCompanyFbsInfoResponseDropOffPoints> |  | Информация о drop-off пунктах. |
| drop_off_points[].address | string |  | Адрес drop-off пункта. |
| drop_off_points[].box_count | integer (int32) |  | Количество коробок в drop-off пункте. |
| drop_off_points[].id | integer (int64) |  | Идентификатор drop-off пункта. |
| drop_off_points[].name | string |  | Название drop-off пункта. |
| drop_off_points[].pass_info.count | integer (int32) |  | Количество пропусков на drop-off пункт. |
| drop_off_points[].pass_info.is_required | boolean |  | Признак, нужен ли пропуск на drop-off пункт. |
| drop_off_points[].place_id | integer (int64) |  | Идентификатор склада, на который приедет отгрузка. |
| drop_off_points[].returns_count | integer (int32) |  | Количество возвратов в drop-off пункте. |
| drop_off_points[].utc_offset | string |  | Смещение часового пояса времени отгрузки от UTC-0. |
| drop_off_points[].warehouses_ids | array<string> |  | Идентификатор складов продавца. |
| has_next | boolean |  | Признак, есть ли ещё пункты, где продавца ожидают возвраты. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
