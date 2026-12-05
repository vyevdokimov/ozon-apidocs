---
spec: seller
path: /v2/polygon/bind
method: POST
operation_id: PolygonBind
tags: [PolygonAPI]
deprecated: false
---

# POST /v2/polygon/bind

**operationId:** `PolygonBind`  
**Теги:** PolygonAPI  
**Статус:** актуален

**Связать метод доставки с полигоном**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2PolygonBindRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| delivery_method_id | integer (int64) | да | Идентификатор метода доставки. |
| polygon_id | integer (int64) | да | Идентификатор полигона. |
| time | integer (int64) | да | Время доставки в минутах. |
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
