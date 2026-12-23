---
spec: seller
path: /v1/fbp/act-from/create
method: POST
operation_id: FbpAPI_FbpCreateAct
tags: [DeliveryFBP]
deprecated: false
---

# POST /v1/fbp/act-from/create

**operationId:** `FbpAPI_FbpCreateAct`  
**Теги:** DeliveryFBP  
**Статус:** актуален

**Сгенерировать акт приёмки**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpCreateActRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_id | string | да | Идентификатор поставки. |
| language | object (fbp.v1.FbpCreateActRequest.Language.Enum) |  |  |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| errors | array<FbpCreateActResponseCreateActErrorReason> |  | Причина ошибки: - `CREATE_ACT_ERROR_REASON_UNSPECIFIED` — не определена; - `INVALID_ORDER_TYPE` — нельзя создать акт для указанного идентификатора поставки. |
| errors | array<FbpCreateActResponseCreateActErrorReason> |  | Причина ошибки: - `CREATE_ACT_ERROR_REASON_UNSPECIFIED` — не определена; - `INVALID_ORDER_TYPE` — нельзя создать акт для указанного идентификатора поставки. |
| file_uuid | string |  | Идентификатор акта приёмки. |
| is_success | boolean |  | `true`, если в запросе нет ошибок. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
