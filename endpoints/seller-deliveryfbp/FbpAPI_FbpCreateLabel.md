---
spec: seller
path: /v1/fbp/label/create
method: POST
operation_id: FbpAPI_FbpCreateLabel
tags: [DeliveryFBP]
deprecated: false
---

# POST /v1/fbp/label/create

**operationId:** `FbpAPI_FbpCreateLabel`  
**Теги:** DeliveryFBP  
**Статус:** актуален

**Создать задание на генерацию этикеток**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpCreateLabelRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_id | string | да | Идентификатор поставки. |

## Ответы

### 200 — Задание создано

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | string |  | Идентификатор задания на генерацию этикеток. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
