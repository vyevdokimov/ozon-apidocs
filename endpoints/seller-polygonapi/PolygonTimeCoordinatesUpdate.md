---
spec: seller
path: /v1/polygon/time/coordinates/update
method: POST
operation_id: PolygonTimeCoordinatesUpdate
tags: [PolygonAPI]
deprecated: false
---

# POST /v1/polygon/time/coordinates/update

**operationId:** `PolygonTimeCoordinatesUpdate`  
**Теги:** PolygonAPI  
**Статус:** актуален

**Обновить координаты полигона доставки**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1PolygonTimeCoordinatesUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| coordinates | string | да | Новые координаты полигона доставки в формате `[[[lat,long],[lat,long]]]`. |
| delivery_method_id | integer (int64) | да | Идентификатор метода доставки. |
| polygon_id | integer (int64) | да | Идентификатор полигона. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Успешно


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
