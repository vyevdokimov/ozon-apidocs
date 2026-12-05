---
spec: seller
path: /v1/polygon/bind
method: POST
operation_id: PolygonAPI_BindPolygon
tags: [PolygonAPI]
deprecated: false
---

# POST /v1/polygon/bind

**operationId:** `PolygonAPI_BindPolygon`  
**Теги:** PolygonAPI  
**Статус:** актуален

**Свяжите метод доставки с полигоном доставки**

Метод устаревает и будет отключён в будущем. Переключитесь на /v2/polygon/bind .

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `polygonv1PolygonBindRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| delivery_method_id | integer (int32) | да | Идентификатор метода доставки. |
| polygons | array<PolygonBindRequestpolygon> | да | Список полигонов. |
| polygons[].polygon_id | integer (int64) | да | Идентификатор полигона. |
| polygons[].time | integer (int64) | да | Время в минутах, за которое доставят товар в этом полигоне. |
| warehouse_location.lat | string | да | Географическая широта расположения склада. |
| warehouse_location.lon | string | да | Географическая долгота расположения склада. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| — | object |  |  |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  |  |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Сообщение об ошибке: - **delivery target polygons not provided** — полигоны не переданы; - **no delivery method id provided** — delivery_method_id не передан; - **no warehouse points provided** — не передана координата склада; - **polygon id .... not found** — переданы ID полигонов, которые не найдены в базе данных; - **not found polygon for warehouse point** — точка склада не принадлежит ни одному переданному полигону. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
