---
spec: seller
path: /v1/fbp/act-to/create
method: POST
operation_id: FbpAPI_FbpCreateConsignmentNote
tags: [DeliveryFBP]
deprecated: false
---

# POST /v1/fbp/act-to/create

**operationId:** `FbpAPI_FbpCreateConsignmentNote`  
**Теги:** DeliveryFBP  
**Статус:** актуален

**Сгенерировать транспортную накладную**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpCreateConsignmentNoteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_id | string | да | Идентификатор поставки. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | string |  | Идентификатор транспортной накладной. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
