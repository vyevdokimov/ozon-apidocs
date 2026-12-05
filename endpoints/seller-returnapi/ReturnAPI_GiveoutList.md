---
spec: seller
path: /v1/return/giveout/list
method: POST
operation_id: ReturnAPI_GiveoutList
tags: [ReturnAPI]
deprecated: false
---

# POST /v1/return/giveout/list

**operationId:** `ReturnAPI_GiveoutList`  
**Теги:** ReturnAPI  
**Статус:** актуален

**Список возвратных отгрузок**

Метод для получения списка активных возвратов. Возвратная отгрузка становится активной после сканирования штрихкода. После сканирования штрихкода второй раз активная выдача переходит в статус неактивной.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GiveoutListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. |
| limit | integer (int64) | да | Количество элементов в ответе. |

## Ответы

### 200 — Список возвратных отгрузок

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| giveouts | array<GiveoutListResponseGiveoutDetails> |  | Идентификатор отгрузки. |
| giveouts[].approved_articles_count | integer (int32) |  | Количество товаров в отгрузке. |
| giveouts[].created_at | string (date-time) |  | Дата и время. |
| giveouts[].giveout_id | integer (int64) |  | Идентификатор отгрузки. |
| giveouts[].giveout_status | object (v1GiveoutStatus) |  |  |
| giveouts[].total_articles_count | integer (int32) |  | Общее количество товаров, которые нужно забрать со склада. |
| giveouts[].warehouse_address | string |  | Адрес склада. |
| giveouts[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| giveouts[].warehouse_name | string |  | Название склада. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
