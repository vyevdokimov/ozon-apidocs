---
spec: seller
path: /v3/chat/list
method: POST
operation_id: ChatAPI_ChatListV3
tags: [ChatAPI]
deprecated: false
---

# POST /v3/chat/list

**operationId:** `ChatAPI_ChatListV3`  
**Теги:** ChatAPI  
**Статус:** актуален

**Список чатов**

Возвращает информацию о чатах по указанным фильтрам.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v3ChatList`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.chat_status | object (v3ChatListRequestFilterChatStatus) |  |  |
| filter.unread_only | boolean |  | Фильтр по чатам с непрочитанными сообщениями. |
| limit | integer (int64) | да | Количество значений в ответе. Значение по умолчанию — 30. Максимальное значение — 100. |
| cursor | string |  | Указатель для выборки следующих данных. |

## Ответы

### 200 — Список чатов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| chats | array<v3ChatInfo> |  | Данные чатов. |
| total_unread_count | integer (int64) |  | Общее количество непрочитанных сообщений. |
| cursor | string |  | Указатель для выборки следующих данных. |
| has_next | boolean |  | Признак, что в ответе вернулись не все чаты: - `true` — сделайте повторный запрос с новым параметром `cursor` для получения остальных чатов; - `false` — ответ содержит все чаты для фильтра, который был задан в запросе. |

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
