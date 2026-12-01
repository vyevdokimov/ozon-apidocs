---
spec: seller
path: /v1/pass/list
method: POST
operation_id: PassList
tags: [Pass]
deprecated: false
---

# POST /v1/pass/list

**operationId:** `PassList`  
**Теги:** Pass  
**Статус:** актуален

**Список пропусков**

## Параметры

Параметров нет.

## Тело запроса

Схема: `arrivalpassArrivalPassListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.arrival_pass_ids | array<string> |  | Фильтр по идентификатору пропуска. |
| filter.arrival_reason | string |  | Фильтр по цели въезда: - `FBS_DELIVERY` — отгрузка. - `FBS_RETURN` — вывоз возвратов. Если параметр не указан, учитываются обе цели. Указанная причина должна быть в списке причин в пропусках. |
| filter.dropoff_point_ids | array<string> |  | Фильтр по точке отгрузки. |
| filter.only_active_passes | boolean |  | `true`, чтобы получить только активные заявки на пропуск. |
| filter.warehouse_ids | array<string> |  | Фильтр по складу продавца. Можно получить с помощью метода [/v1/warehouse/list](#operation/WarehouseAPI_WarehouseList). |
| limit | integer (int32) | да | Ограничение по количеству записей в ответе. |

## Ответы

### 200 — Список пропусков

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| arrival_passes | array<arrivalpassArrivalPassListResponseArrivalPass> |  | Список пропусков для перевозки. |
| arrival_passes[].arrival_pass_id | integer (int64) |  | Идентификатор пропуска. |
| arrival_passes[].arrival_reasons | array<string> |  | Цель приезда. |
| arrival_passes[].arrival_time | string (date-time) |  | Дата и время въезда в формате UTC. |
| arrival_passes[].driver_name | string |  | ФИО водителя. |
| arrival_passes[].driver_phone | string |  | Номер телефона водителя. |
| arrival_passes[].dropoff_point_id | integer (int64) |  | Идентификатор точки отгрузки. |
| arrival_passes[].is_active | boolean |  | `true`, если заявка активна. |
| arrival_passes[].vehicle_license_plate | string |  | Номер автомобиля. |
| arrival_passes[].vehicle_model | string |  | Модель автомобиля. |
| arrival_passes[].warehouse_id | integer (int64) |  | Идентификатор склада продавца. |
| cursor | string |  | Указатель для выборки следующих данных. Если параметр пустой, данных больше нет. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
