---
spec: seller
path: /v1/warehouse/erfbs/aggregator/delivery-method/update
method: POST
operation_id: WarehouseERFBSAggregatorDeliveryMethodUpdate
tags: [rFBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/erfbs/aggregator/delivery-method/update

**operationId:** `WarehouseERFBSAggregatorDeliveryMethodUpdate`  
**Теги:** rFBSWarehouseSetup  
**Статус:** актуален

**Обновить метод доставки «Партнёры Ozon»**

[Подробнее о схеме rFBS Express](https://seller-edu.ozon.ru/rfbs/scheme-of-work/rfbs-express#%D1%87%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-realfbs-express)

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseERFBSAggregatorDeliveryMethodUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| courier_comment | string |  | Комментарий для курьера. |
| is_courier_phone_same_as_warehouse | boolean |  | `true`, если номер телефона курьера совпадает с номером телефона склада. Если `is_courier_phone_same_as_warehouse = true`, текущий номер телефона будет указан в `courier_phones`. |
| courier_phones | array<string> |  | Номера телефонов для связи с курьером. |
| cut_in | integer (int64) |  | Время сборки. |
| deliver_to_pvz | boolean |  | `true`, если доставка Ozon Express в пункт выдачи Ozon. |
| delivery_costs.min_weight | integer (int64) |  | Минимальный вес в килограммах. |
| delivery_costs.max_weight | integer (int64) |  | Максимальный вес в килограммах. |
| delivery_costs.min_order_price | integer (int64) |  | Минимальная стоимость заказа в копейках. |
| delivery_costs.max_order_price | integer (int64) |  | Максимальная стоимость заказа в копейках. |
| delivery_costs.seller_payment | integer (int64) |  | Цена в копейках. |
| delivery_method_id | integer (int64) | да | Идентификатор метода доставки. |
| name | string |  | Название метода доставки. |
| return_settings.contact_days | integer (int64) |  | Количество дней, за которое вы свяжетесь с покупателем. Параметр обязательный, если `return_method = COURIER`. |
| return_settings.post_office_zipcode | string |  | Индекс отделения Почты России. |
| return_settings.return_method | object (v1WarehouseERFBSAggregatorDeliveryMethodUpdateRequestReturnSettingsReturnMethodEnum) |  |  |
| return_settings.return_point_id | integer (int64) |  | Идентификатор пункта возврата. Получите значение параметра методом [/v1/warehouse/rfbs/return-point/list](#operation/WarehouseRfbsReturnPointList). |
| return_settings.transport_company_name | string | да | Название транспортной компании. Параметр обязательный, если `return_method = TRANSPORT_COMPANY`. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string |  | Идентификатор операции. Получите статус операции методом [/v1/warehouse/operation/status](#operation/GetWarehouseFBSOperationStatus). |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
