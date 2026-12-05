---
spec: seller
path: /v1/warehouse/erfbs/aggregator/create
method: POST
operation_id: WarehouseERFBSAggregatorCreate
tags: [rFBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/erfbs/aggregator/create

**operationId:** `WarehouseERFBSAggregatorCreate`  
**Теги:** rFBSWarehouseSetup  
**Статус:** актуален

**Создать склад с методом доставки «Партнёры Ozon»**

[Подробнее о схеме realFBS Express](https://seller-edu.ozon.ru/rfbs/scheme-of-work/rfbs-express#%D1%87%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-realfbs-express)

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseERFBSAggregatorCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| address_coordinates.latitude | number (double) | да | Широта. |
| address_coordinates.longitude | number (double) | да | Долгота. |
| is_auto_assembly | boolean |  | `true`, если на складе доступна автосборка. |
| delivery_method.courier_comment | string |  | Комментарий для курьера. |
| delivery_method.is_courier_phone_same_as_warehouse | boolean |  | `true`, если номер телефона курьера совпадает с номером телефона склада. Если `is_courier_phone_same_as_warehouse = true`, текущий номер телефона будет указан в `courier_phones`. |
| delivery_method.courier_phones | array<string> | да | Номера телефонов для связи с курьером. |
| delivery_method.cut_in | integer (int64) | да | Время сборки. |
| delivery_method.deliver_to_pvz | boolean | да | `true`, если доставка Ozon Express в пункт выдачи Ozon. |
| delivery_method.delivery_costs.min_weight | integer (int64) |  | Минимальный вес в килограммах. |
| delivery_method.delivery_costs.max_weight | integer (int64) |  | Максимальный вес в килограммах. |
| delivery_method.delivery_costs.min_order_price | integer (int64) |  | Минимальная стоимость заказа в копейках. |
| delivery_method.delivery_costs.max_order_price | integer (int64) |  | Максимальная стоимость заказа в копейках. |
| delivery_method.delivery_costs.seller_payment | integer (int64) |  | Цена в копейках. |
| delivery_method.name | string | да | Название метода доставки. |
| delivery_method.return_settings.contact_days | integer (int64) |  | Количество дней, за которое вы свяжетесь с покупателем. Параметр обязательный, если `return_method = COURIER`. |
| delivery_method.return_settings.post_office_zipcode | string |  | Индекс отделения Почты России для [«лёгкого возврата»](https://seller-edu.ozon.ru/rfbs/vozvraty/vozvraty#%C2%AB%D0%BB%D1%91%D0%B3%D0%BA%D0%B8%D0%B8-%D0%B2%D0%BE%D0%B7%D0%B2%D1%80%D0%B0%D1%82%C2%BB-%D0%BF%D0%BE%D1%87%D1%82%D0%BE%D0%B8-%D1%80%D0%BE%D1%81%D1%81%D0%B8%D0%B8). |
| delivery_method.return_settings.return_method | object (v1WarehouseERFBSAggregatorCreateRequestDeliveryMethodReturnSettingsReturnMethodEnum) | да |  |
| delivery_method.return_settings.return_point_id | integer (int64) |  | Идентификатор пункта возврата. Получите значение параметра методом [/v1/warehouse/rfbs/return-point/list](#operation/WarehouseRfbsReturnPointList). |
| delivery_method.return_settings.transport_company_name | string |  | Название транспортной компании. Параметр обязательный, если `return_method = TRANSPORT_COMPANY`. |
| min_order_value | integer (int64) |  | Минимальная стоимость заказа. |
| name | string | да | Название склада. |
| phone | string | да | Номер телефона склада. |
| timetable_warehouse.holidays | array<v1WarehouseERFBSAggregatorCreateRequestHolidays> |  | Выходные дни склада. |
| timetable_warehouse.holidays[].day | string |  | День в формате `YYYY-MM-DD`. |
| timetable_warehouse.holidays[].from | string |  | Время начала выходного дня в формате `HH:MM`. |
| timetable_warehouse.holidays[].to | string |  | Время окончания выходного дня в формате `HH:MM`. |
| timetable_warehouse.working_days | array<v1WarehouseERFBSAggregatorCreateRequestWorkingDays> | да | Рабочие дни склада. |
| timetable_warehouse.working_days[].day | object (v1WarehouseERFBSAggregatorCreateRequestWorkingDaysDayEnum) | да |  |
| timetable_warehouse.working_days[].from | string | да | Время начала рабочего дня в формате `HH:MM`. |
| timetable_warehouse.working_days[].to | string | да | Время окончания рабочего дня в формате `HH:MM`. |

## Ответы

### 200 — Склад создан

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
