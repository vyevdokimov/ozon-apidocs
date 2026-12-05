---
spec: seller
path: /v2/posting/fbs/act/get-postings
method: POST
operation_id: PostingAPI_ActPostingList
tags: [DeliveryFBS]
deprecated: false
---

# POST /v2/posting/fbs/act/get-postings

**operationId:** `PostingAPI_ActPostingList`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Список отправлений в акте**

Возвращает список отправлений в акте по его идентификатору.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2PostingFBSActGetPostingsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| id | int (int64) | да | Идентификатор акта. Получите значение параметра методом [/v2/posting/fbs/act/list](#operation/PostingAPI_FbsActList) или [/v1/carriage/create](#operation/CarriageAPI_CarriageCreate). |

## Ответы

### 200 — Список отправлений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<v2PostingFBSActGetPostingsResult> |  | Информация об отправлениях. |
| result[].id | integer (int64) |  | Идентификатор акта. |
| result[].is_blr_traceable | boolean |  | `true`, если товар прослеживаемый. |
| result[].multi_box_qty | integer (int32) |  | Количество коробок, в которые упакован товар. |
| result[].posting_number | string |  | Номер отправления. |
| result[].scanit | string |  | Штрихкод ScanIt с этикетки. |
| result[].status | string |  | Статус отправления. |
| result[].seller_error | string |  | Расшифровка кода ошибки. |
| result[].updated_at | string (date-time) |  | Дата и время обновления записи об отправлении. |
| result[].created_at | string (date-time) |  | Дата и время создания записи об отправлении. |
| result[].products | array<v2PostingFBSActGetProducts> |  | Список товаров в отправлении. |
| result[].products | array<v2PostingFBSActGetProducts> |  | Список товаров в отправлении. |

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
