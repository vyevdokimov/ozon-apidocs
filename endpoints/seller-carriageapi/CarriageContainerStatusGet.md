---
spec: seller
path: /v1/carriage/container/status/get
method: POST
operation_id: CarriageContainerStatusGet
tags: [CarriageAPI]
deprecated: false
---

# POST /v1/carriage/container/status/get

**operationId:** `CarriageContainerStatusGet`  
**Теги:** CarriageAPI  
**Статус:** актуален

**Получить статус грузомест FBS**

Вы можете оставить обратную связь по этому методу в комментариях к обсуждению в [сообществе разработчиков Ozon for dev](https://dev.ozon.ru/community/2059-Beta-metody-dlia-raboty-s-doveritelnoi-priemkoi/).

## Параметры

Параметров нет.

## Тело запроса

Схема: `carriagev1CarriageContainerStatusGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| container_ids | array<string> | да | Идентификаторы грузомест. |

## Ответы

### 200 — Статус грузомест

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| containers | array<carriagev1CarriageContainerStatusGetResponseContainers> |  | Список грузомест. |
| containers[].container_id | integer (int64) |  | Идентификатор грузоместа. |
| containers[].status | string |  | Статус грузоместа. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
