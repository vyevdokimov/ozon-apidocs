---
spec: seller
path: /v1/carriage/container/create
method: POST
operation_id: CarriageContainerCreate
tags: [CarriageAPI]
deprecated: false
---

# POST /v1/carriage/container/create

**operationId:** `CarriageContainerCreate`  
**Теги:** CarriageAPI  
**Статус:** актуален

**Создать грузоместо**

Вы можете оставить обратную связь по этому методу в комментариях к обсуждению в [сообществе разработчиков Ozon for dev](https://dev.ozon.ru/community/2059-Beta-metody-dlia-raboty-s-doveritelnoi-priemkoi/).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `carriagev1CarriageContainerCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cargo_type | string | да | Тип грузоместа: - `box` — коробка; - `pallet` — палета. |
| containers_count | integer (int32) | да | Количество грузомест. |
| sort_type | string | да | Тип сортировки: - `sort` — сортируемый; - `non-sort` — несортируемый. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Грузоместо создано

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| container_ids | array<string> |  | Идентификаторы грузомест. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
