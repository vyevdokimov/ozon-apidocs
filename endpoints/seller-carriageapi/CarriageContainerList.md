---
spec: seller
path: /v1/carriage/container/list
method: POST
operation_id: CarriageContainerList
tags: [CarriageAPI]
deprecated: false
---

# POST /v1/carriage/container/list

**operationId:** `CarriageContainerList`  
**Теги:** CarriageAPI  
**Статус:** актуален

**Получить список грузомест**

Вы можете оставить обратную связь по этому методу в комментариях к обсуждению в [сообществе разработчиков Ozon for dev](https://dev.ozon.ru/community/2059-Beta-metody-dlia-raboty-s-doveritelnoi-priemkoi/).

## Параметры

Параметров нет.

## Тело запроса

Схема: `carriagev1CarriageContainerListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.cargo_type | string |  | Тип грузоместа: - `box` — коробка; - `pallet` — палета. |
| filter.created_from | string (date-time) | да | Дата начала периода создания грузоместа. |
| filter.created_to | string (date-time) | да | Дата окончания периода создания грузоместа. |
| filter.sort_type | string | да | Тип сортировки грузоместа: - `sort` — сортируемый; - `non-sort` — несортируемый. |
| filter.statuses | array<string> |  | Статус грузоместа: - `new` — создано, но не подтверждено; - `formed` — подтверждено; - `acceptance_in_progress` — началась приёмка в СЦ; - `cancelled` — расформировано из-за непривоза или отмены продавцом; - `finished` — расформировано на СЦ; - `approve_enqueued` — система поставила задачу на подтверждение состава грузоместа; - `approve_in_process` — подтверждение состава грузоместа в процессе; - `approved` — состав грузоместа подтверждён; - `approve_failed` — не удалось подтвердить состав грузоместа, оно осталось пустым; - `added` — добавлено на палету; - `cancellation_enqueded` — система по… |
| filter.warehouse_id | integer (int64) |  | Идентификатор склада продавца. |
| limit | integer (int64) |  | Количество значений в ответе. Значение по умолчанию — 100. |
| sort_dir | object (carriagev1CarriageContainerListRequestSortDirEnum) |  |  |

## Ответы

### 200 — Список грузомест

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| containers | array<carriagev1CarriageContainerListResponseContainers> |  | Информация о грузоместах. |
| containers[].available_actions | array<string> |  | Действия с грузоместом: - `approve` — подтвердить состав; - `get_label_container` — получить этикетку; - `delete` — удалить; - `place_box_into_pallet` — добавить коробку на палету; - `remove_box_from_pallet` — убрать коробку с палеты; - `place_posting_into_container` — перенести отправление в другое грузоместо; - `remove_posting_from_container` — убрать отправление из грузоместа; - `get_documents` — получить транспортную накладную. |
| containers[].cargo_type | string |  | Тип грузоместа. |
| containers[].container_id | integer (int64) |  | Идентификатор грузоместа. |
| containers[].container_number | integer (int32) |  | Порядковый номер грузоместа. |
| containers[].count_of_postings | integer (int32) |  | Количество отправлений в грузоместе. |
| containers[].created_at | string (date-time) |  | Дата создания грузоместа в UTC. |
| containers[].related_containers | array<object> |  | Дочерние грузоместа. |
| containers[].sort_type | string |  | Тип сортировки грузоместа: - `sort` — сортируемый; - `non-sort` — несортируемый. |
| containers[].status | string |  | Статус грузоместа. |
| containers[].warehouse_date | string |  | Дата создания грузоместа в часовом поясе склада. |
| containers[].warehouse_id | integer (int64) |  | Идентификатор склада продавца. |
| containers[].warehouse_name | string |  | Название склада. |
| containers[].weight | number (float) |  | Суммарный вес отправлений в грузоместе, кг. |
| cursor | string |  | Указатель для выборки следующих данных. Если параметр пустой, данных больше нет. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
