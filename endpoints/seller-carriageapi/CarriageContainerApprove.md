---
spec: seller
path: /v1/carriage/container/approve
method: POST
operation_id: CarriageContainerApprove
tags: [CarriageAPI]
deprecated: false
---

# POST /v1/carriage/container/approve

**operationId:** `CarriageContainerApprove`  
**Теги:** CarriageAPI  
**Статус:** актуален

**Подтвердить состав грузоместа**

Вы можете оставить обратную связь по этому методу в комментариях к обсуждению в [сообществе разработчиков Ozon for dev](https://dev.ozon.ru/community/2059-Beta-metody-dlia-raboty-s-doveritelnoi-priemkoi/).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `carriagev1CarriageContainerApproveRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| container_ids | array<string> | да | Идентификаторы грузомест. |

## Ответы

### 200 — Состав подтверждён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_containers | array<carriagev1CarriageContainerApproveResponseErrorContainers> |  | Ошибки по грузоместам. |
| error_containers[].container_id | integer (int64) |  | Идентификатор грузоместа. |
| error_containers[].error_message | string |  | Текст ошибки. |
| task_id | integer (int64) |  | Идентификатор задания. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
