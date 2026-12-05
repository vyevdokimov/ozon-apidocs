---
spec: seller
path: /v1/carriage/container/remove-postings
method: POST
operation_id: CarriageContainerRemovePostings
tags: [CarriageAPI]
deprecated: false
---

# POST /v1/carriage/container/remove-postings

**operationId:** `CarriageContainerRemovePostings`  
**Теги:** CarriageAPI  
**Статус:** актуален

**Убрать отправления из грузоместа**

Вы можете оставить обратную связь по этому методу в комментариях к обсуждению в [сообществе разработчиков Ozon for dev](https://dev.ozon.ru/community/2059-Beta-metody-dlia-raboty-s-doveritelnoi-priemkoi/).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `carriagev1CarriageContainerRemovePostingsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| container_id | integer (int64) | да | Идентификатор грузоместа. |
| posting_numbers | array<string> | да | Номера отправлений. |

## Ответы

### 200 — Задание создано

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_postings | array<carriagev1CarriageContainerRemovePostingsResponseErrorPostings> |  | Ошибки по отправлениям. |
| error_postings[].error_message | string |  | Текст ошибки. |
| error_postings[].posting_number | string |  | Номер отправления. |
| task_id | integer (int64) |  | Идентификатор задания. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
