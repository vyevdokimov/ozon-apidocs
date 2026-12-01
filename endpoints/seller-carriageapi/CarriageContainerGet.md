---
spec: seller
path: /v1/carriage/container/get
method: POST
operation_id: CarriageContainerGet
tags: [CarriageAPI]
deprecated: false
---

# POST /v1/carriage/container/get

**operationId:** `CarriageContainerGet`  
**Теги:** CarriageAPI  
**Статус:** актуален

**Получить информацию о грузоместах**

Вы можете оставить обратную связь по этому методу в комментариях к обсуждению в [сообществе разработчиков Ozon for dev](https://dev.ozon.ru/community/2059-Beta-metody-dlia-raboty-s-doveritelnoi-priemkoi/).

## Параметры

Параметров нет.

## Тело запроса

Схема: `carriagev1CarriageContainerGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| container_id | integer (int64) | да | Идентификатор грузоместа. |

## Ответы

### 200 — Информация о грузоместах

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| available_actions | array<string> |  | Действия с грузоместом: - `approve` — подтвердить состав; - `get_label_container` — получить этикетку; - `delete` — удалить; - `place_box_into_pallet` — добавить коробку на палету; - `remove_box_from_pallet` — убрать коробку с палеты; - `place_posting_into_container` — перенести отправление в другое грузоместо; - `remove_posting_from_container` — убрать отправление из грузоместа; - `get_documents` — получить транспортную накладную. |
| cargo_type | string |  | Тип грузоместа. |
| container_id | integer (int64) |  | Идентификатор грузоместа. |
| container_number | integer (int32) |  | Порядковый номер грузоместа. |
| count_of_postings | integer (int32) |  | Количество отправлений в грузоместе. |
| created_at | string (date-time) |  | Дата создания грузоместа в UTC. |
| parent_container_id | integer (int64) |  | Идентификатор родительского грузоместа. |
| postings | array<carriagev1CarriageContainerGetResponsePostings> |  | Список отправлений. |
| postings[].available_actions | array<string> |  | Действия с отправлением. |
| postings[].in_process_at | string (date-time) |  | Дата и время начала обработки отправления. |
| postings[].posting_number | string |  | Номер отправления. |
| postings[].products | array<carriagev1CarriageContainerGetResponsePostingsProducts> |  | Список товаров. |
| postings[].products | array<carriagev1CarriageContainerGetResponsePostingsProducts> |  | Список товаров. |
| postings[].sort_type | string |  | Тип сортировки грузоместа: - `sort` — сортируемый; - `non-sort` — несортируемый. |
| postings[].weight | number (float) |  | Вес отправления, кг. |
| related_container_ids | array<string> |  | Идентификаторы дочерних грузомест. |
| sort_type | string |  | Тип сортировки грузоместа: - `sort` — сортируемый; - `non-sort` — несортируемый. |
| status | string |  | Статус грузоместа. |
| warehouse_date | string |  | Дата создания грузоместа в часовом поясе склада. |
| warehouse_id | integer (int64) |  | Идентификатор склада продавца. |
| warehouse_name | string |  | Название склада. |
| weight | number (float) |  | Суммарный вес отправлений в грузоместе, кг. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
