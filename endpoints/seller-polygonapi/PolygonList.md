---
spec: seller
path: /v1/polygon/list
method: POST
operation_id: PolygonList
tags: [PolygonAPI]
deprecated: false
---

# POST /v1/polygon/list

**operationId:** `PolygonList`  
**Теги:** PolygonAPI  
**Статус:** актуален

**Получить список установленных полигонов на метод доставки**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1PolygonListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| delivery_method_id | integer (int64) | да | Идентификатор метода доставки. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Список полигонов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| polygons | array<PolygonListResponsePolygon> |  | Список полигонов. |
| polygons[].coordinates | string |  | Координаты полигона доставки в формате `[[[lat,long],[lat,long]]]`. |
| polygons[].polygon_id | integer (int64) |  | Идентификатор полигона. |
| polygons[].time | integer (int64) |  | Время доставки в минутах. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
