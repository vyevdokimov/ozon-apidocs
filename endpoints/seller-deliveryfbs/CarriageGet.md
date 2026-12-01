---
spec: seller
path: /v1/carriage/get
method: POST
operation_id: CarriageGet
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/carriage/get

**operationId:** `CarriageGet`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Информация о перевозке**

## Параметры

Параметров нет.

## Тело запроса

Схема: `carriageCarriageGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| carriage_id | integer (int64) | да | Идентификатор перевозки. |

## Ответы

### 200 — Информация о перевозке

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| act_type | string |  | Тип акта приёма-передачи. Актуально для продавцов FBS. |
| all_blr_traceable | boolean |  | `true`, если отгрузка с прослеживаемыми товарами. |
| is_waybill_enabled | boolean |  | `true`, если доступна печать транспортной накладной. |
| is_econom | boolean |  | `true`, если отгрузка относится к товарам «Суперэконом». |
| arrival_pass_ids | array<string> |  | Список идентификаторов пропусков, оформленных на перевозку. |
| available_actions | array<string> |  | Доступные действия с перевозкой: - `get_shipping_list` — получить лист отгрузки; - `get_act_of_acceptance` — получить акт приёма-передачи; - `get_waybill` — получить товарную накладную в формате PDF; - `set_arrival_passes` — [оформить пропуск](#operation/carriagePassCreate). |
| cancel_availability.is_cancel_available | boolean |  | `true`, если перевозку можно отменить. |
| cancel_availability.reason | string |  | Причина, почему перевозку нельзя отменить. |
| carriage_id | integer (int64) |  | Идентификатор перевозки. |
| company_id | integer (int64) |  | Идентификатор продавца. |
| containers_count | integer (int32) |  | Количество грузовых мест. |
| created_at | string (date-time) |  | Дата создания перевозки. |
| delivery_method_id | integer (int64) |  | Идентификатор метода доставки. |
| departure_date | string |  | Дата выполнения перевозки. |
| first_mile_type | string |  | Тип первой мили. |
| has_postings_for_next_carriage | boolean |  | `true`, если есть отправления, которые не попали в перевозку, но нужно отгрузить. |
| integration_type | string |  | Тип перевозки. |
| is_container_label_printed | boolean |  | `true`, если вы уже напечатали этикетки на грузовые места. |
| is_partial | boolean |  | `true`, если перевозка частичная. |
| partial_num | integer (int64) |  | Порядковый номер частичной перевозки. |
| retry_count | integer (int32) |  | Количество повторных попыток создания перевозки. |
| status | string |  | Статус перевозки: - `new`, `awaiting_retry`, `in_process`, `success`, `pending` — ожидает подтверждения; - `error` — в перевозке найдены ошибки; - `received`, `formed`, `sended`, `completion_enqueued`, `completion_processing`, `completion_failed` — сформирована; - `completed` — завершена; - `cancelation_enqueued`, `cancelation_processing`, `cancelation_failed` — отменена. |
| tpl_provider_id | integer (int64) |  | Идентификатор провайдера доставки. |
| updated_at | string (date-time) |  | Дата последнего обновления информации о перевозке. |
| warehouse_id | integer (int64) |  | Идентификатор склада. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
