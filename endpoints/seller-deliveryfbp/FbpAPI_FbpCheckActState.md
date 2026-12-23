---
spec: seller
path: /v1/fbp/act-from/get
method: POST
operation_id: FbpAPI_FbpCheckActState
tags: [DeliveryFBP]
deprecated: false
---

# POST /v1/fbp/act-from/get

**operationId:** `FbpAPI_FbpCheckActState`  
**Теги:** DeliveryFBP  
**Статус:** актуален

**Получить статус генерации акта приёмки**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpCheckActStateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| file_uuid | string | да | Идентификатор акта приёмки. |
| language | object (fbp.v1.FbpCheckActStateRequest.Language.Enum) |  |  |

## Ответы

### 200 — Статус генерации акта приёмки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cdn_url | string |  | Ссылка на акт приёмки. |
| error | object (FbpCheckActStateResponseErrorReason) |  |  |
| status | object (v1FbpCheckActStateResponseStatus) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
