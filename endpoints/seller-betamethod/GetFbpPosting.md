---
spec: seller
path: /v1/posting/fbp/get
method: POST
operation_id: GetFbpPosting
tags: [BetaMethod]
deprecated: false
---

# POST /v1/posting/fbp/get

**operationId:** `GetFbpPosting`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить информацию об отправлении по идентификатору**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2237-Novyi-metod-polucheniia-FBP-postingov-po-identifikatoru-otpravleniia/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `posting.v1.GetFbpPostingRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Идентификатор отправления. |

## Ответы

### 200 — Информация об отправлении

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting.analytics_data.city | string |  | Город доставки. |
| posting.analytics_data.delivery_date_begin | string (date-time) |  | Дата и время начала доставки. |
| posting.analytics_data.delivery_date_end | string (date-time) |  | Дата и время конца доставки. |
| posting.analytics_data.delivery_type | string |  | Способ доставки. |
| posting.analytics_data.region | string |  | Регион доставки. |
| posting.analytics_data.warehouse_id | integer (int64) |  | Идентификатор склада. |
| posting.cancellation.cancel_reason | string |  | Причина отмены. |
| posting.cancellation.cancel_reason_id | integer (int64) |  | Идентификатор причины отмены отправления. |
| posting.cancellation.cancellation_initiator | string |  | Инициатор отмены. |
| posting.cancellation.cancellation_type | string |  | Тип отмены. |
| posting.financial_data.cluster_from | string |  | Код региона, откуда отправляется заказ. |
| posting.financial_data.cluster_to | string |  | Код региона, куда доставляется заказ. |
| posting.financial_data.delivery_amount | number (double) |  | Стоимость доставки. |
| posting.financial_data.products | array<posting.v1.GetFbpPostingResponse.Posting.FinancialData.Products> |  | Список товаров в заказе. |
| posting.financial_data.products | array<posting.v1.GetFbpPostingResponse.Posting.FinancialData.Products> |  | Список товаров в заказе. |
| posting.in_process_at | string (date-time) |  | Дата и время начала обработки отправления. |
| posting.order_date | string (date-time) |  | Дата создания заказа. |
| posting.order_id | integer (int64) |  | Идентификатор заказа, к которому относится отправление. |
| posting.order_number | string |  | Номер заказа, к которому относится отправление. |
| posting.posting_number | string |  | Идентификатор отправления. |
| posting.products | array<posting.v1.GetFbpPostingResponse.Posting.Products> |  | Список товаров в отправлении. |
| posting.products[].has_imei | boolean |  | `true`, если есть IMEI. |
| posting.products[].marketplace_seller_price | object (money.MoneyFBPget) |  |  |
| posting.products[].name | string |  | Название товара. |
| posting.products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| posting.products[].quantity | integer (int32) |  | Количество товара. |
| posting.products[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| posting.products[].weight_max | number (double) |  | Максимальный вес экземпляра. |
| posting.status | string |  | Статус отправления: - `acceptance_in_progress` — идёт приёмка; - `arbitration` — арбитраж; - `awaiting_approve` — ожидает подтверждения; - `awaiting_deliver` — ожидает отгрузки; - `awaiting_packaging` — ожидает упаковки; - `awaiting_registration` — ожидает регистрации; - `cancelled` — отменено; - `client_arbitration` — клиентский арбитраж доставки; - `delivered` — доставлено; - `delivering` — доставляется; - `driver_pickup` — у водителя; - `not_accepted` — не принято на сортировочном центре. |
| posting.substatus | string |  | Подстатус отправления: - `posting_acceptance_in_progress` — идёт приёмка; - `posting_in_arbitration` — арбитраж; - `posting_created` — создано; - `posting_in_carriage` — в перевозке; - `posting_not_in_carriage` — не добавлено в перевозку; - `posting_registered` — зарегистрировано; - `posting_transferring_to_delivery`, если `status = awaiting_deliver` — передаётся в доставку; - `posting_transferring_to_delivery`, если `status = awaiting_registration` — передаётся курьеру; - `posting_awaiting_passport_data` — ожидает паспортных данных; - `posting_awaiting_registration` — ожидает регистрации; - … |
| posting.tpl_provider_id | integer (int64) |  | Идентификатор провайдера доставки. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
