---
spec: seller
path: /v1/delivery/point/info
method: POST
operation_id: DeliveryPointInfo
tags: [DeliveryAPI]
deprecated: false
---

# POST /v1/delivery/point/info

**operationId:** `DeliveryPointInfo`  
**Теги:** DeliveryAPI  
**Статус:** актуален

**Получить информацию о точке самовывоза**

Возвращает подробную информацию о точке самовывоза для пользователя.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1DeliveryPointInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| map_point_ids | array<string> |  | Идентификаторы точек на карте. |

## Ответы

### 200 — Информация о точке самовывоза

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| points | array<v1DeliveryPointInfoResponsePoint> |  | Информация о пунктах самовывоза. |
| points[].delivery_method.address | string |  | Адрес. |
| points[].delivery_method.address_details | object (DeliveryMethodAddressDetails) |  |  |
| points[].delivery_method.coordinates | object (PointDeliveryMethodCoordinates) |  |  |
| points[].delivery_method.delivery_type | object (DeliveryPointInfoResponsePointDeliveryMethodDeliveryType) |  |  |
| points[].delivery_method.description | string |  | Описание. |
| points[].delivery_method.fitting_rooms_count | integer (int64) |  | Количество гардеробов. |
| points[].delivery_method.holidays | array<DeliveryMethodHolidays> |  | Праздничные дни. |
| points[].delivery_method.holidays_filled | boolean |  | `true`, если праздники заполнены. |
| points[].delivery_method.images | array<string> |  | Изображения. |
| points[].delivery_method.location_id | string |  | Идентификатор локации. |
| points[].delivery_method.map_point_id | integer (int64) |  | Идентификатор точки на карте. |
| points[].delivery_method.name | string |  | Название. |
| points[].delivery_method.properties | array<DeliveryMethodProperties> |  | Свойства. |
| points[].delivery_method.pvz_rating | integer (int64) |  | Рейтинг пункта выдачи заказов. |
| points[].delivery_method.storage_period | integer (int64) |  | Период хранения. |
| points[].delivery_method.working_hours | array<DeliveryMethodWorkingHours> |  | Часы работы. |
| points[].enabled | boolean |  | `true`, если пункт самовывоза доступен. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
