---
spec: seller
path: /v2/posting/fbs/act/list
method: POST
operation_id: PostingAPI_FbsActList
tags: [DeliveryFBS]
deprecated: false
---

# POST /v2/posting/fbs/act/list

**operationId:** `PostingAPI_FbsActList`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Список актов по отгрузкам**

Возвращает список актов по отгрузкам с возможностью отфильтровать отгрузки по периоду, статусу и типу интеграции.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2PostingFBSActListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.date_from | string | да | Начальная дата создания отгрузок. |
| filter.date_to | string | да | Конечная дата создания отгрузок. |
| filter.integration_type | string |  | Тип интеграции со службой доставки: - `ozon` — доставка силами Ozon. - `aggregator` — доставка внешней службой, Ozon регистрирует заказ. - `3pl_tracking` — доставка внешней службой, продавец регистрирует заказ. - `non_integrated` — доставка силами продавца. |
| filter.status | array<string> |  | Статусы перевозок: - `new` — новая, - `awaiting_retry` — повторная попытка создания, - `in_process` — собирается, - `success` — создана, - `error` — ошибка при создании, - `sended` — отправлена, - `received` — получена, - `formed` — собрана, - `cancelled` — отменена, - `pending` — в очереди на сборку, - `completion_enqueued` — в очереди на завершение, - `completion_processing` — в процессе завершения, - `completion_failed` — ошибка при завершении, - `cancelation_enqueued` — в очереди на отмену, - `cancelation_processing` — в процессе отмены, - `cancelation_failed` — ошибка при отмене, - `comp… |
| limit | integer (int64) | да | Максимальное количество актов в ответе. |

## Ответы

### 200 — Список актов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<v2PostingFBSActListResult> |  | Результат запроса. |
| result[].id | int (int64) |  | Идентификатор отгрузки. |
| result[].delivery_method_id | int (int64) |  | Идентификатор метода доставки. |
| result[].delivery_method_name | string |  | Название метода доставки. |
| result[].integration_type | string |  | Тип интеграции со службой доставки: - `ozon` — доставка через Ozon логистику. - `3pl` — доставка внешней службой, продавец регистрирует заказ. |
| result[].containers_count | int (int32) |  | Число грузовых мест. |
| result[].status | string |  | Статус отгрузки. |
| result[].departure_date | string |  | Дата отгрузки. |
| result[].created_at | string (date-time) |  | Дата создания записи об отгрузке. |
| result[].updated_at | string (date-time) |  | Дата обновления записи об отгрузке. |
| result[].act_type | string |  | Тип акта приёма-передачи для FBS продавцов. |
| result[].is_partial | boolean |  | Признак частичной перевозки. `true`, если перевозка частичная. Частичная перевозка значит, что отгрузка была разделена на несколько частей и по каждой из частей формируются отдельные акты. |
| result[].has_postings_for_next_carriage | boolean |  | Признак наличия подлежащих отгрузке отправлений, которые не попали в текущую перевозку. `true`, если такие отправления есть. |
| result[].partial_num | integer (int64) |  | Порядковый номер частичной перевозки. |
| result[].related_docs.act_of_acceptance | object |  | Информация про акт приёма-передачи. |
| result[].related_docs.act_of_mismatch | object |  | Информация про акт о расхождениях. |
| result[].related_docs.act_of_excess | object |  | Информация про акт об излишках. |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
