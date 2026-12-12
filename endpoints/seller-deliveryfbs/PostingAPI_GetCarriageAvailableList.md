---
spec: seller
path: /v1/posting/carriage-available/list
method: POST
operation_id: PostingAPI_GetCarriageAvailableList
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/posting/carriage-available/list

**operationId:** `PostingAPI_GetCarriageAvailableList`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Список доступных перевозок**

20 марта 2026 года отключим метод. Переключитесь на /v2/carriage/delivery/list . Метод для получения перевозок, по которым нужно распечатать штрихкод для отгрузки и документы: - для продавцов из России — лист отгрузки и транспортную накладную; - для продавцов из СНГ — акт и транспортную накладную.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `postingv1GetCarriageAvailableListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| delivery_method_id | integer (int64) | да | Фильтр по методу доставки. Можно получить с помощью метода [/v2/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodListV2). |
| departure_date | string (date-time) |  | Дата отгрузки. По умолчанию — текущая дата. |

## Ответы

### 200 — Список перевозок

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<GetCarriageAvailableListResponseResult> |  | Результат работы метода. |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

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
