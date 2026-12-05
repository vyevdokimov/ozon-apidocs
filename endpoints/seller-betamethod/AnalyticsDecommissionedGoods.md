---
spec: seller
path: /v1/analytics/decommissioned-goods
method: POST
operation_id: AnalyticsDecommissionedGoods
tags: [BetaMethod]
deprecated: false
---

# POST /v1/analytics/decommissioned-goods

**operationId:** `AnalyticsDecommissionedGoods`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить отчёт о списанных товарах**

Соответствует разделу **FBO → Списанные товары** в личном кабинете. Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2287-Novyi-metod-dlia-polucheniia-Otcheta-spisannye-tovary/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `analytics.v1.AnalyticsDecommissionedGoodsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.compensation | array<analytics.v1.AnalyticsDecommissionedGoodsRequest.Filter.Compensation.Enum> |  | Тип компенсации: - `NO_COMPENSATION` — без компенсации; - `PRELIMINARY_COMPENSATION` — предварительная компенсация; - `CLOSED_COMPENSATION` — выплаченная компенсация. |
| filter.compensation | array<analytics.v1.AnalyticsDecommissionedGoodsRequest.Filter.Compensation.Enum> |  | Тип компенсации: - `NO_COMPENSATION` — без компенсации; - `PRELIMINARY_COMPENSATION` — предварительная компенсация; - `CLOSED_COMPENSATION` — выплаченная компенсация. |
| filter.date_from | string (date-time) | да | Дата, с которой данные отображаются в отчёте. |
| filter.date_to | string (date-time) | да | Дата, по которую данные отображаются в отчёте. |
| filter.delivery_schema | object (analytics.v1.AnalyticsDecommissionedGoodsRequest.Filter.DeliverySchema.Enum) | да |  |
| filter.dispose_reasons | array<analytics.v1.AnalyticsDecommissionedGoodsRequest.Filter.DisposeReason.Enum> |  | Причина списания: - `ECONOM_UTILIZATION` — возвраты по тарифу «Эконом»; - `SELLER_UTILIZATION` — вы заказали утилизацию; - `MISSED_DEADLINE` — вы не забрали возврат в срок; - `MISSED_COURIER_DELIVERY` — вы не приняли возврат у курьера; - `PROHIBITED_FOR_SALE` — товар запрещён к продаже; - `EXPIRED` — истёк срок годности товара; - `DAMAGED_DUE_TO_PACKAGING` — товар повреждён во время упаковки; - `DAMAGED_BY_CUSTOMER` — товар повреждён покупателем; - `SPILLED_DUE_TO_PACKAGING` — товар пролился или просыпался во время упаковки; - `OZON_DEFECT` — брак по вине Ozon; - `OZON_LOSS` — потеря по вине … |
| filter.dispose_reasons | array<analytics.v1.AnalyticsDecommissionedGoodsRequest.Filter.DisposeReason.Enum> |  | Причина списания: - `ECONOM_UTILIZATION` — возвраты по тарифу «Эконом»; - `SELLER_UTILIZATION` — вы заказали утилизацию; - `MISSED_DEADLINE` — вы не забрали возврат в срок; - `MISSED_COURIER_DELIVERY` — вы не приняли возврат у курьера; - `PROHIBITED_FOR_SALE` — товар запрещён к продаже; - `EXPIRED` — истёк срок годности товара; - `DAMAGED_DUE_TO_PACKAGING` — товар повреждён во время упаковки; - `DAMAGED_BY_CUSTOMER` — товар повреждён покупателем; - `SPILLED_DUE_TO_PACKAGING` — товар пролился или просыпался во время упаковки; - `OZON_DEFECT` — брак по вине Ozon; - `OZON_LOSS` — потеря по вине … |
| filter.posting_number | string |  | Номер отправления. |
| filter.skus | array<string> |  | Идентификаторы товаров в системе Ozon — SKU. |
| filter.supply_id | integer (int64) |  | Идентификатор поставки. |
| page | integer (int32) | да | Номер страницы, возвращаемой в запросе. |
| page_size | integer (int32) | да | Количество элементов на странице. |
| sort_by | object (analytics.v1.AnalyticsDecommissionedGoodsRequest.SortBy.Enum) |  |  |
| sort_dir | object (analytics.v1.AnalyticsDecommissionedGoodsRequest.SortDir.Enum) |  |  |

## Ответы

### 200 — Отчёт о списанных товарах

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<analytics.v1.AnalyticsDecommissionedGoodsResponse.Item> |  | Информация о товарах. |
| items[].compensation_price | number (double) |  | Сумма выплаченной компенсации. |
| items[].compensation_type | object (analytics.v1.AnalyticsDecommissionedGoodsResponse.Item.Compensation.Enum) |  |  |
| items[].date | string (date-time) |  | Дата списания товара. |
| items[].delivery_schema | object (analytics.v1.AnalyticsDecommissionedGoodsResponse.Item.DeliverySchema.Enum) |  |  |
| items[].disposal_fee | number (double) |  | Начисление за утилизацию товара. |
| items[].dispose_reason | object (analytics.v1.AnalyticsDecommissionedGoodsResponse.Item.DisposeReason.Enum) |  |  |
| items[].posting_number | string |  | Номер отправления. |
| items[].quantity | integer (int32) |  | Количество товаров в списании. |
| items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| items[].supply_id | integer (int64) |  | Идентификатор поставки. |
| total_count | integer (int32) |  | Количество оставшихся товаров, которые можно получить в ответе. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
