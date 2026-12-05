---
spec: seller
path: /v3/chat/history
method: POST
operation_id: ChatAPI_ChatHistoryV3
tags: [ChatAPI]
deprecated: false
---

# POST /v3/chat/history

**operationId:** `ChatAPI_ChatHistoryV3`  
**Теги:** ChatAPI  
**Статус:** актуален

**История чата**

Возвращает историю сообщений чата. По умолчанию от самого нового сообщения к старым. Получите список чатов с покупателем `chats.chat.chat_type="Buyer_Seller"` в ответе метода [/v3/chat/list](#operation/ChatAPI_ChatListV3).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v3ChatHistoryRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| chat_id | string | да | Идентификатор чата. |
| direction | string |  | Направление сортировки сообщений: - `Forward` — от старых к новым. - `Backward` — от новых к старым. Значение по умолчанию — `Backward`. Количество сообщений можно установить в параметре `limit`. |
| filter.message_ids | array<string> |  | Идентификаторы сообщений. |
| from_message_id | integer (uint64) |  | Идентификатор сообщения, с которого нужно начать вывод истории чата. По умолчанию — последнее видимое сообщение. Параметр `from_message_id` обязательный, если `direction = Forward`. |
| limit | integer (int64) |  | Количество сообщений в ответе. По умолчанию — 50. Максимальное значение — 1000. |

## Ответы

### 200 — История чата

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | Признак, что в ответе вернули не все сообщения. |
| messages | array<v3ChatMessage> |  | Массив сообщений, отсортированный в соответствии с параметром `direction` из тела запроса. |
| messages[].context.order_number | string |  | Номер заказа. |
| messages[].context.sku | string |  | Идентификатор товара в системе Ozon — SKU. |
| messages[].created_at | string (date-time) |  | Дата создания сообщения. |
| messages[].data | array<string> |  | Массив с содержимым сообщения в формате Markdown. |
| messages[].is_image | boolean |  | Признак, что сообщение содержит изображение. |
| messages[].is_read | boolean |  | Признак, что сообщение прочитано. |
| messages[].message_id | integer (uint64) |  | Идентификатор сообщения. |
| messages[].moderate_image_status | object (ChatMessageModerateImageStatus) |  | Статус модерации изображения. |
| messages[].user.id | string |  | Идентификатор участника чата. |
| messages[].user.type | string |  | Тип участника чата: - `Customer` — покупатель, - `Seller` — продавец, - `Crm` — системные сообщения, - `Courier` — курьер, - `Support` — поддержка, - `NotificationUser` — уведомления. |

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
