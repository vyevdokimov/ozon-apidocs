---
spec: seller
path: /v1/carriage/create
method: POST
operation_id: CarriageAPI_CarriageCreate
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/carriage/create

**operationId:** `CarriageAPI_CarriageCreate`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Создание отгрузки**

Перед началом работы проверьте возможность создания отгрузки методом /v2/carriage/delivery/list . Если methods.carriages.available_actions = create , вы можете создать отгрузку. Если вы продавец не из России, обратите внимание на доступность рекомендованного времени в личном кабинете. Используйте метод для создания первой FBS отгрузки. В неё попадут все отправления со статусом «Готов к отгрузке». Созданная отгрузка получит статус `new`. Для отгрузки в статусе `new` можно перезаписать состав отправлений методом [/v1/carriage/set-postings](#operation/CarriageAPI_SetPostings). Если из отгрузки и…

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1CarriageCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| all_blr_traceable | boolean |  | `true`, если нужно создать отгрузку с прослеживаемыми товарами. |
| delivery_method_id | integer (int64) |  | Идентификатор метода доставки. |
| departure_date | string (date-time) |  | Дата отгрузки. По умолчанию — текущая дата. |

## Ответы

### 200 — Информация об отгрузке

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| carriage_id | integer (int64) |  | Идентификатор перевозки. |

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
