---
spec: seller
path: /v4/posting/fbs/list
method: POST
operation_id: PostingFbsList
tags: [FBS]
deprecated: false
---

# POST /v4/posting/fbs/list

**operationId:** `PostingFbsList`  
**Теги:** FBS  
**Статус:** актуален

**Получить список отправлений**

Возвращает список отправлений за указанный период времени — он должен быть не больше одного года. Чтобы получать актуальную дату отгрузки, регулярно обновляйте информацию об отправлениях или подключите [пуш-уведомления](#tag/push_start).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `posting.v4.PostingFbsListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.delivery_method_ids | array<string> |  | Идентификатор способа доставки. Можно получить с помощью метода [/v1/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodList). |
| filter.integration_type_flow | array<string> |  | Процесс обработки отправления: - `ozon` — доставка силами Ozon; - `aggregator` — доставка внешней службой, Ozon регистрирует заказ; - `non_integrated` — доставка силами продавца; - `3pl_tracking` — доставка внешней службой, продавец регистрирует заказ; - `hybrid` — гибридная интеграция; - `hybrid_aggregator` — гибридная интеграция с доставкой внешней службой, Ozon регистрирует заказ; - `hybrid_non_integrated` — гибридная интеграция с доставкой силами продавца; - `hybrid_3pl_tracking` — гибридная интеграция с доставкой внешней службой, продавец регистрирует заказ; - `click_and_collect` — брони… |
| filter.is_blr_traceable | boolean |  | `true`, если товар отслеживаемый. |
| filter.last_changed_status_date.from | string (date-time) |  | Дата начала периода. |
| filter.last_changed_status_date.to | string (date-time) |  | Дата окончания периода. |
| filter.order_id | integer (int64) |  | Идентификатор заказа. |
| filter.order_numbers | array<string> |  | Номера заказов, к которым относятся отправления. |
| filter.provider_ids | array<string> |  | Идентификатор службы доставки. Можно получить с помощью метода [/v1/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodList). |
| filter.since | string (date-time) | да | Дата начала периода, за который нужно получить список отправлений. |
| filter.statuses | array<string> |  | Статус отправления: - `awaiting_registration` — ожидает регистрации; - `acceptance_in_progress` — идёт приёмка; - `awaiting_approve` — ожидает подтверждения; - `awaiting_packaging` — ожидает упаковки; - `awaiting_deliver` — ожидает отгрузки; - `arbitration` — арбитраж; - `client_arbitration` — клиентский арбитраж доставки; - `delivering` — доставляется; - `driver_pickup` — у водителя; - `delivered` — доставлено; - `cancelled` — отменено; - `not_accepted` — не принято на сортировочном центре; - `sent_by_seller` – отправлено продавцом. |
| filter.to | string (date-time) | да | Дата конца периода, за который нужно получить список отправлений. |
| filter.warehouse_ids | array<string> |  | Идентификатор склада. Можно получить с помощью метода [/v1/warehouse/list](#operation/WarehouseAPI_WarehouseList). |
| limit | integer (int64) | да | Количество значений в ответе. |
| sort_dir | object (posting.v4.PostingFbsListRequest.SortDir.Enum) |  |  |
| translit | boolean |  | `true`, чтобы включить транслитерацию адреса из кириллицы в латиницу. |
| with.analytics_data | boolean |  | `true`, чтобы добавить в ответ данные аналитики. |
| with.barcodes | boolean |  | `true`, чтобы добавить в ответ штрихкоды отправления. |
| with.financial_data | boolean |  | `true`, чтобы добавить в ответ финансовые данные. |
| with.legal_info | boolean |  | `true`, чтобы добавить в ответ юридическую информацию. |

## Ответы

### 200 — Список отправлений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| has_next | boolean |  | `true`, если в ответе вернулись не все отправления. |
| postings | array<posting.v4.PostingFbsListResponse.Postings> |  | Список отправлений. |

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
