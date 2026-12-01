---
spec: seller
path: /v1/fbp/label/get
method: POST
operation_id: FbpAPI_FbpGetLabel
tags: [DeliveryFBP]
deprecated: false
---

# POST /v1/fbp/label/get

**operationId:** `FbpAPI_FbpGetLabel`  
**Теги:** DeliveryFBP  
**Статус:** актуален

**Получить статус задания на генерацию этикеток**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpGetLabelRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | string | да | Идентификатор задания на генерацию этикеток. |
| supply_id | string | да | Идентификатор поставки. |

## Ответы

### 200 — Задание создано

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| label_url | string |  | Ссылка на этикетки для поставки. |
| state | object (FbpGetLabelResponseLabelCreationStateTypeEnum) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
