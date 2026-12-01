---
spec: seller
path: /v1/carriage/container/task/info
method: POST
operation_id: CarriageContainerTaskInfo
tags: [CarriageAPI]
deprecated: false
---

# POST /v1/carriage/container/task/info

**operationId:** `CarriageContainerTaskInfo`  
**Теги:** CarriageAPI  
**Статус:** актуален

**Получить статус задачи грузового места**

Вы можете оставить обратную связь по этому методу в комментариях к обсуждению в [сообществе разработчиков Ozon for dev](https://dev.ozon.ru/community/2059-Beta-metody-dlia-raboty-s-doveritelnoi-priemkoi/).

## Параметры

Параметров нет.

## Тело запроса

Схема: `carriagev1CarriageContainerTaskInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| task_id | integer (int64) |  | Идентификатор задачи. Получите его в ответе метода /v1/carriage/container/fill или /v1/carriage/container/approve . |

## Ответы

### 200 — Статус задачи

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_message | string |  | Текст ошибки. |
| status | string |  | Статус выполнения задачи: - `pending` — в ожидании; - `in_progress` — в процессе; - `completed` — выполнено; - `failed` — ошибка при выполнении; |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
