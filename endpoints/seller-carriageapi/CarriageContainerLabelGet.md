---
spec: seller
path: /v1/carriage/container/label/get
method: POST
operation_id: CarriageContainerLabelGet
tags: [CarriageAPI]
deprecated: false
---

# POST /v1/carriage/container/label/get

**operationId:** `CarriageContainerLabelGet`  
**Теги:** CarriageAPI  
**Статус:** актуален

**Получить этикетку по грузоместам**

Вы можете оставить обратную связь по этому методу в комментариях к обсуждению в [сообществе разработчиков Ozon for dev](https://dev.ozon.ru/community/2059-Beta-metody-dlia-raboty-s-doveritelnoi-priemkoi/).

## Параметры

Параметров нет.

## Тело запроса

Схема: `carriagev1CarriageContainerLabelGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| container_ids | array<string> |  | Идентификаторы грузомест. |

## Ответы

### 200 — Список этикеток

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| content.content_type | string |  | Тип файла. |
| content.file_content | string (byte) |  | Содержание файла в бинарном виде. |
| content.file_name | string |  | Название файла. |
| error_containers | array<carriagev1CarriageContainerLabelGetResponseErrorContainers> |  | Ошибки грузомест, по которым не удалось сформировать этикетку. |
| error_containers[].container_id | integer (int64) |  | Идентификатор грузоместа. |
| error_containers[].error_message | string |  | Текст ошибки. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
