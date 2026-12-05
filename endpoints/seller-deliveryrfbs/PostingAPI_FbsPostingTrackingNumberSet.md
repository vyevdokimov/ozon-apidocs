---
spec: seller
path: /v2/fbs/posting/tracking-number/set
method: POST
operation_id: PostingAPI_FbsPostingTrackingNumberSet
tags: [DeliveryrFBS]
deprecated: false
---

# POST /v2/fbs/posting/tracking-number/set

**operationId:** `PostingAPI_FbsPostingTrackingNumberSet`  
**Теги:** DeliveryrFBS  
**Статус:** актуален

**Добавить трек-номера**

Добавить трек-номера к отправлениям. Вы можете передать до 20 трек-номеров за раз.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `postingFbsPostingTrackingNumberSetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| tracking_numbers | array<FbsPostingTrackingNumberSetRequestTrackingNumber> | да | Массив с парами идентификатор отправления — трек-номер. |
| tracking_numbers[].posting_number | string | да | Идентификатор отправления. |
| tracking_numbers[].tracking_number | string | да | Трек-номер отправления. |

## Ответы

### 200 — Трек-номер добавлен

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<FbsPostingMoveStatusResponseMoveStatus> |  | Результат работы метода. |
| result[].error | string |  | Ошибка при обработке запроса. |
| result[].posting_number | string |  | Номер отправления. |
| result[].result | boolean |  | Если запрос выполнен без ошибок — `true`. |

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
