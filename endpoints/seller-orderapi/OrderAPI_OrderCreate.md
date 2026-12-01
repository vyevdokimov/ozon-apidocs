---
spec: seller
path: /v2/order/create
method: POST
operation_id: OrderAPI_OrderCreate
tags: [OrderAPI]
deprecated: false
---

# POST /v2/order/create

**operationId:** `OrderAPI_OrderCreate`  
**Теги:** OrderAPI  
**Статус:** актуален

**Создать заказ**

Создаёт заказ для покупателя и получателя в системе Ozon. Передайте вариант доставки из ответа метода [/v2/delivery/checkout](#operation/DeliveryCheckout). В ответе могут быть не все отправления. Получите список всех отправлений по номеру заказа `order_number` методом: - [/v2/posting/fbo/list](#operation/PostingAPI_GetFboPostingList) — для схемы FBO; - [/v3/posting/fbs/list](#operation/PostingAPI_GetFbsPostingListV3) — для схемы FBS. Значение параметра `delivery_schema` должно совпадать с тем, что вы передали в [/v2/delivery/checkout](#operation/DeliveryCheckout).

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1OrderCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| buyer.email | string | да | Электронная почта. |
| buyer.first_name | string | да | Имя. |
| buyer.last_name | string | да | Фамилия. |
| buyer.middle_name | string |  | Отчество. |
| buyer.phone | string | да | Номер телефона. |
| delivery.courier.apartment | string |  | Квартира. |
| delivery.courier.city | string | да | Город. |
| delivery.courier.comment | string |  | Комментарий. |
| delivery.courier.coordinates.latitude | number (double) | да | Широта. |
| delivery.courier.coordinates.longitude | number (double) | да | Долгота. |
| delivery.courier.country | string | да | Страна. |
| delivery.courier.entrance | string |  | Подъезд. |
| delivery.courier.floor | string |  | Этаж. |
| delivery.courier.house_number | string | да | Номер дома. |
| delivery.courier.intercom | string |  | Код домофона. |
| delivery.courier.region | string |  | Регион. |
| delivery.courier.street | string |  | Улица. |
| delivery.courier.zip_code | string |  | Индекс. |
| delivery.pick_up.map_point_id | integer (int64) | да | Идентификатор точки выдачи на карте. |
| delivery_schema | object (OrderCreateRequestV2DeliverySchemaEnum) | да |  |
| recipient.recipient_first_name | string | да | Имя. |
| recipient.recipient_last_name | string | да | Фамилия. |
| recipient.recipient_middle_name | string |  | Отчество. |
| recipient.recipient_phone | string | да | Номер телефона. |
| splits | array<OrderCreateRequestSplit> | да | Информация об отправлениях в заказе. |
| splits[].delivery_method.delivery_method_id | integer (int64) | да | Идентификатор способа доставки. |
| splits[].delivery_method.delivery_type | object (DeliveryTypeEnum) | да |  |
| splits[].delivery_method.logistic_date_range.from | string (date-time) | да | Время начала интервала. |
| splits[].delivery_method.logistic_date_range.to | string (date-time) | да | Время конца интервала. |
| splits[].delivery_method.price.currency_code | string |  | Код валюты. |
| splits[].delivery_method.price.nanos | integer (int32) |  | Часть стоимости в копейках. |
| splits[].delivery_method.price.units | integer (int64) |  | Часть стоимости в рублях. |
| splits[].delivery_method.timeslot_id | integer (int64) | да | Идентификатор таймслота. |
| splits[].items | array<SplitItem> | да | Товары в отправлении. |
| splits[].items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| splits[].items[].price | object (OrderCreateRequestPrice) | да |  |
| splits[].items[].quantity | integer (int64) | да | Количество товара. |
| splits[].items[].sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |
| splits[].warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Заказ создан

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_number | string |  | Номер заказа. |
| postings | array<string> |  | Отправления. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
