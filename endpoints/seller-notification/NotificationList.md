---
spec: seller
path: /v1/notification/list
method: POST
operation_id: NotificationList
tags: [Notification]
deprecated: false
---

# POST /v1/notification/list

**operationId:** `NotificationList`  
**Теги:** Notification  
**Статус:** актуален

**Получить информацию по подключённым URL-адресам**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `notification.v1.NotificationListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| availability_statuses | array<notification.v1.NotificationListRequest.AvailabilityStatus.Enum> |  | Информация о доступности URL-адресов: - `GREEN` — активен; - `YELLOW` — нестабилен; - `RED` — недоступен. |
| availability_statuses | array<notification.v1.NotificationListRequest.AvailabilityStatus.Enum> |  | Информация о доступности URL-адресов: - `GREEN` — активен; - `YELLOW` — нестабилен; - `RED` — недоступен. |
| limit | integer (uint64) |  | Количество элементов в ответе. |
| offset | integer (uint64) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. |
| sort_dir | object (notification.v1.NotificationListRequest.SortDir.Enum) |  |  |

## Ответы

### 200 — Подключённые URL-адреса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| availability_status_thresholds | array<notification.v1.NotificationListResponse.Threshold> | да | Информация о пороговых значениях статусов доступности URL-адресов. |
| availability_status_thresholds[].status | string | да | Статус доступности URL-адреса: - `GREEN` — активен; - `YELLOW` — нестабилен; - `RED` — недоступен. |
| availability_status_thresholds[].threshold | integer (int64) | да | Пороговое значение времени ответа в миллисекундах. |
| total_count | integer (int64) | да | Общее количество подключённых URL-адресов. |
| urls | array<notification.v1.NotificationListResponse.Notification> | да | Подключённые URL-адреса. |
| urls[].availability_status | string | да | Статус доступности URL-адреса: - `GREEN` — активен; - `YELLOW` — нестабилен; - `RED` — недоступен. |
| urls[].availability_status_date | string (date-time) | да | Дата и время последнего обновления статуса доступности URL-адреса. |
| urls[].created_at | string (date-time) | да | Дата подключения URL-адреса. |
| urls[].disable_reason | string | да | Причина отключения URL-адреса: - `SELLER` — отключён продавцом; - `AVAILABILITY` — отключён из-за недоступности; - `ADMIN` — отключён администратором. |
| urls[].enable | boolean | да | `true`, если URL-адрес включён. |
| urls[].id | integer (int64) | да | Идентификатор URL-адреса. |
| urls[].problematic_type | string | да | Тип пуш-уведомления, из-за которого отключён URL-адрес. |
| urls[].reason_details | string | да | Причина отключения администратором. |
| urls[].types | array<notification.v1.NotificationListResponse.Notification.NotificationType> | да | Типы уведомлений. |
| urls[].types | array<notification.v1.NotificationListResponse.Notification.NotificationType> |  | Типы уведомлений. |
| urls[].url | string | да | URL-адрес. |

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
