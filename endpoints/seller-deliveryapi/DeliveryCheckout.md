---
spec: seller
path: /v2/delivery/checkout
method: POST
operation_id: DeliveryCheckout
tags: [DeliveryAPI]
deprecated: false
---

# POST /v2/delivery/checkout

**operationId:** `DeliveryCheckout`  
**Теги:** DeliveryAPI  
**Статус:** актуален

**Получить доступные варианты доставки**

Проверяет доступность доставки товаров на указанный адрес или в точку выдачи и отображает сроки доставки. Проверяйте наличие товаров и маршруты во время оформления заказа, чтобы точно рассчитать сроки доставки.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1DeliveryCheckoutRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| buyer_phone | string |  | Номер телефона покупателя. |
| delivery_schema | object (v2DeliveryCheckoutRequestV2DeliverySchemaEnum) |  |  |
| delivery_type.courier.coordinates.latitude | number (double) | да | Широта. Не может быть равна нулю. |
| delivery_type.courier.coordinates.longitude | number (double) | да | Долгота. Не может быть равна нулю. |
| delivery_type.pick_up.map_point_id | integer (int64) |  | Идентификатор пункта самовывоза. |
| items | array<v1DeliveryCheckoutRequestItem> | да | Информация о товарах. |
| items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| items[].quantity | integer (int64) | да | Количество товара. |
| items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| splits | array<DeliveryCheckoutResponseSplit> |  | Результат запроса. |
| splits[].commissions.total | object (money.MoneySplitCommission) |  |  |
| splits[].delivery_method.delivery_time_zone_offset | integer (int64) |  | Смещение часового пояса доставки в минутах. |
| splits[].delivery_method.delivery_type | object (DeliveryMethodDeliveryTypeEnum) |  |  |
| splits[].delivery_method.id | integer (int64) |  | Идентификатор метода доставки. |
| splits[].delivery_method.name | string |  | Название метода доставки. |
| splits[].delivery_method.timeslots | array<DeliveryMethodTimeslot> |  | Таймслоты. |
| splits[].delivery_method.unavailable_reason | object (DeliveryCheckoutResponseUnavailableReasonEnum) |  |  |
| splits[].delivery_method.warehouse_time_zone_offset | integer (int64) |  | Смещение часового пояса склада в минутах. |
| splits[].delivery_schema | object (DeliveryCheckoutResponseV2SplitDeliverySchemaEnum) |  |  |
| splits[].items | array<DeliveryCheckoutResponseSplitItem> |  | Информация о товарах. |
| splits[].items | array<DeliveryCheckoutResponseSplitItem> |  | Информация о товарах. |
| splits[].unavailable_reason | object (DeliveryCheckoutResponseUnavailableReasonEnum) |  |  |
| splits[].warehouse_id | integer (int64) |  | Идентификатор склада. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny_v2DeliveryCheckout> |  | Дополнительная информация об ошибке. |
| details[].@type | string |  | Тип протокола передачи данных. |
| details[].code | string |  | Идентификатор ошибки: `USER_DELIVERY_UNAVAILABLE` — нельзя доставить товары этому покупателю. |
| details[].message | string |  | Описание ошибки. |
| message | string |  | Описание ошибки. |
