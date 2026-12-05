---
spec: seller
path: /v1/polygon/time/set
method: POST
operation_id: PolygonTimeSet
tags: [PolygonAPI]
deprecated: false
---

# POST /v1/polygon/time/set

**operationId:** `PolygonTimeSet`  
**Теги:** PolygonAPI  
**Статус:** актуален

**Установить новое время доставки в полигоне**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1PolygonTimeSetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| current_time | integer (int64) | да | Текущее время доставки в минутах. |
| delivery_method_id | integer (int64) | да | Идентификатор метода доставки. |
| new_time | integer (int64) | да | Новое время доставки в минутах. |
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
