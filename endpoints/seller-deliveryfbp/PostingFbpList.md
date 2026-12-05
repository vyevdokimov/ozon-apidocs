---
spec: seller
path: /v1/posting/fbp/list
method: POST
operation_id: PostingFbpList
tags: [DeliveryFBP]
deprecated: false
---

# POST /v1/posting/fbp/list

**operationId:** `PostingFbpList`  
**Теги:** DeliveryFBP  
**Статус:** актуален

**Получить список отправлений**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/2054-Novyi-beta-metod-dlia-raboty-s-FBP-postingami-v-Seller-API/ ) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `posting.v1.PostingFbpListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.name | string |  | Название товара. |
| filter.offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| filter.posting_numbers | array<string> |  | Номера отправлений. |
| filter.since | string (date-time) |  | Начало периода. |
| filter.statuses | array<string> |  | Статус отправления. |
| filter.to | string (date-time) |  | Конец периода. |
| limit | integer (int64) |  | Количество значений в ответе. |
| sort_by | string |  | Параметр, по которому сортируются отправления: - `last_change_status_date` — по дате последнего изменения статуса; - `in_process_at` — по дате начала обработки. |
| sort_dir | object (posting.v1.PostingFbpListRequest.SortDir.Enum) |  |  |

## Ответы

### 200 — Список отправлений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| postings | array<posting.v1.PostingFbpListResponse.Postings> |  | Список отправлений. |
| postings[].financial_data.cluster_from | string |  | Код региона, откуда отправляется заказ. |
| postings[].financial_data.cluster_to | string |  | Код региона, куда доставляется заказ. |
| postings[].financial_data.delivery_amount | number (double) |  | Стоимость доставки. |
| postings[].financial_data.products | array<posting.v1.PostingFbpListResponse.Postings.FinancialData.Products> |  | Список товаров в заказе. |
| postings[].in_process_at | string (date-time) |  | Дата и время начала обработки отправления. |
| postings[].order_date | string (date-time) |  | Дата создания заказа. |
| postings[].order_id | integer (int64) |  | Идентификатор заказа, к которому относится отправление. |
| postings[].order_number | string |  | Номер заказа, к которому относится отправление. |
| postings[].posting_number | string |  | Номер отправления. |
| postings[].products | array<posting.v1.PostingFbpListResponse.Postings.Products> |  | Список товаров в отправлении. |
| postings[].products | array<posting.v1.PostingFbpListResponse.Postings.Products> |  | Список товаров в отправлении. |
| postings[].provider_id | integer (int64) |  | Идентификатор службы доставки. |
| postings[].status | string |  | Статус отправления: - `acceptance_in_progress` — идёт приёмка; - `arbitration` — арбитраж; - `awaiting_approve` — ожидает подтверждения; - `awaiting_deliver` — ожидает отгрузки; - `awaiting_packaging` — ожидает упаковки; - `awaiting_registration` — ожидает регистрации; - `cancelled` — отменено; - `client_arbitration` — клиентский арбитраж доставки; - `delivered` — доставлено; - `delivering` — доставляется; - `driver_pickup` — у водителя; - `not_accepted` — не принято на сортировочном центре. |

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
