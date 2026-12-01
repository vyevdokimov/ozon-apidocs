---
spec: seller
path: /v1/delivery/point/list
method: POST
operation_id: DeliveryAPI_DeliveryPointList
tags: [DeliveryAPI]
deprecated: false
---

# POST /v1/delivery/point/list

**operationId:** `DeliveryAPI_DeliveryPointList`  
**Теги:** DeliveryAPI  
**Статус:** актуален

**Получить список точек самовывоза**

Возвращает координаты всех точек самовывоза без объединения в кластеры.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1DeliveryPointListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| — | object |  |  |

## Ответы

### 200 — Список точек самовывоза

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| points | array<v1DeliveryPointListResponsePoint> |  | Точки самовывоза. |
| points[].coordinate.lat | number (double) |  | Широта. |
| points[].coordinate.long | number (double) |  | Долгота. |
| points[].map_point_id | integer (int64) |  | Идентификатор точки на карте. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
