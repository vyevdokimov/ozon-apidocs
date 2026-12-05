---
spec: seller
path: /v1/return/giveout/is-enabled
method: POST
operation_id: ReturnAPI_GiveoutIsEnabled
tags: [ReturnAPI]
deprecated: false
---

# POST /v1/return/giveout/is-enabled

**operationId:** `ReturnAPI_GiveoutIsEnabled`  
**Теги:** ReturnAPI  
**Статус:** актуален

**Проверить возможность получения возвратных отгрузок по штрихкоду**

Если у вас есть доступ, в параметре `enabled` будет указано значение `true`.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1Empty`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| — | object |  |  |

## Ответы

### 200 — Результат проверки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| enabled | boolean |  | `true`, если вы можете получить возвратную отгрузку по штрихкоду. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
