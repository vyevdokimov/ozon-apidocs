---
spec: seller
path: /v1/carriage/courier-contact/get
method: POST
operation_id: CarriageCourierContactGet
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/carriage/courier-contact/get

**operationId:** `CarriageCourierContactGet`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Получить контактные данные продавца для курьера**

Возвращает контактные данные продавца, которые добавили или обновили методом [/v1/carriage/courier-contact/set](#operation/CarriageCourierContactSet).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1CarriageCourierContactGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| carriage_id | integer (int64) | да | Идентификатор перевозки. |

## Ответы

### 200 — Контактные данные продавца для курьера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| contact | array<v1CarriageCourierContactGetResponseContact> |  | Информация о контактах продавца. |
| contact[].carriage_id | integer (int64) |  | Идентификатор перевозки. |
| contact[].phone | string |  | Телефон продавца. |
| contact[].wechat_nickname | string |  | WeChat продавца. |
| contact[].comment | string |  | Комментарий для курьера. |
| contact[].updated_at | string (date-time) |  | Дата и время последнего обновления записи в UTC. |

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
