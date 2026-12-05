---
spec: seller
path: /v1/polygon/delete
method: POST
operation_id: PolygonDelete
tags: [PolygonAPI]
deprecated: false
---

# POST /v1/polygon/delete

**operationId:** `PolygonDelete`  
**Теги:** PolygonAPI  
**Статус:** актуален

**Удалить полигон из области доставки**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1PolygonDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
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
