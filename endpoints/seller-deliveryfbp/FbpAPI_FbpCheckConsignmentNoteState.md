---
spec: seller
path: /v1/fbp/act-to/get
method: POST
operation_id: FbpAPI_FbpCheckConsignmentNoteState
tags: [DeliveryFBP]
deprecated: false
---

# POST /v1/fbp/act-to/get

**operationId:** `FbpAPI_FbpCheckConsignmentNoteState`  
**Теги:** DeliveryFBP  
**Статус:** актуален

**Получить статус генерации транспортной накладной**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpCheckConsignmentNoteStateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | string | да | Идентификатор транспортной накладной. |
| supply_id | string | да | Идентификатор поставки. |

## Ответы

### 200 — Статус генерации транспортной накладной

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_message | string |  | Описание ошибки. |
| label_url | string |  | Ссылка на этикетки для поставки. |
| state | object (FbpCheckConsignmentNoteStateResponseStateType) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
