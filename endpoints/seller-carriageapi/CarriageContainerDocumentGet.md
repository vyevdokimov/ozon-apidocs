---
spec: seller
path: /v1/carriage/container/document/get
method: POST
operation_id: CarriageContainerDocumentGet
tags: [CarriageAPI]
deprecated: false
---

# POST /v1/carriage/container/document/get

**operationId:** `CarriageContainerDocumentGet`  
**Теги:** CarriageAPI  
**Статус:** актуален

**Получить документы по грузоместам — ТрН и лист отгрузки**

Вы можете оставить обратную связь по этому методу в комментариях к обсуждению в [сообществе разработчиков Ozon for dev](https://dev.ozon.ru/community/2059-Beta-metody-dlia-raboty-s-doveritelnoi-priemkoi/).

## Параметры

Параметров нет.

## Тело запроса

Схема: `carriagev1CarriageContainerDocumentGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| container_ids | array<string> | да | Идентификаторы грузомест. |

## Ответы

### 200 — Список документов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| content_type | string |  | Тип файла: application или pdf. |
| file_content | string (byte) |  | Содержание файла в бинарном виде. |
| file_name | string |  | Название файла. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
