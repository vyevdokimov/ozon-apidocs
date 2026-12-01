---
spec: seller
path: /v1/delivery/map
method: POST
operation_id: DeliveryMap
tags: [DeliveryAPI]
deprecated: false
---

# POST /v1/delivery/map

**operationId:** `DeliveryMap`  
**Теги:** DeliveryAPI  
**Статус:** актуален

**Отрисовать точки на карте**

Возвращает объединённые кластеры точек самовывоза на области из параметра `viewport`. Используйте значения из параметра `clusters.viewport`, чтобы получить список точек или мелких кластеров внутри большого кластера. Используйте метод [/v1/delivery/point/info](#operation/DeliveryPointInfo), чтобы получить информацию о конкретной точке самовывоза.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1DeliveryMapRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| viewport.left_bottom.lat | number (double) |  | Широта. |
| viewport.left_bottom.long | number (double) |  | Долгота. |
| viewport.right_top.lat | number (double) |  | Широта. |
| viewport.right_top.long | number (double) |  | Долгота. |
| zoom | integer (int32) |  | Масштаб карты. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| clusters | array<DeliveryMapResponseCluster> |  | Кластеры. |
| clusters[].coordinate.lat | number (double) |  | Широта. |
| clusters[].coordinate.long | number (double) |  | Долгота. |
| clusters[].is_same_building | boolean |  | `true`, если все точки находятся в одном здании. |
| clusters[].map_point_ids | array<string> |  | Идентификаторы точек на карте. |
| clusters[].points_count | integer (int32) |  | Количество точек в кластере. |
| clusters[].viewport.left_bottom | object (DeliveryMapResponseClusterCoordinatesLeft) |  |  |
| clusters[].viewport.right_top | object (DeliveryMapResponseClusterCoordinatesRight) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
