---
spec: seller
path: /v1/warehouse/erfbs/non-integrated/create
method: POST
operation_id: WarehouseERFBSNonIntegratedCreate
tags: [rFBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/erfbs/non-integrated/create

**operationId:** `WarehouseERFBSNonIntegratedCreate`  
**Теги:** rFBSWarehouseSetup  
**Статус:** актуален

**Создать склад с методом доставки «Вы или сторонняя служба»**

[Подробнее о схеме realFBS Express](https://seller-edu.ozon.ru/rfbs/scheme-of-work/rfbs-express#%D1%87%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-realfbs-express)

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseERFBSNonIntegratedCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| address_coordinates.latitude | number (double) | да | Широта. |
| address_coordinates.longitude | number (double) | да | Долгота. |
| is_auto_assembly | boolean |  | `true`, если на складе доступна автосборка. |
| delivery_method.courier_cutoff | integer (int64) | да | Скорость отгрузки в доставку. |
| delivery_method.cut_in | integer (int64) | да | Время сборки. |
| delivery_method.delivery_polygons | array<DeliveryMethodDeliveryPolygon> | да | Полигоны доставки, созданные через [/v1/polygon/create](#operation/PolygonAPI_CreatePolygon), с указанием времени доставки в каждый. |
| delivery_method.delivery_polygons[].id | integer (int64) | да | Идентификатор полигона. |
| delivery_method.delivery_polygons[].time | integer (int64) | да | Время в минутах, за которое доставят товар в этом полигоне. |
| delivery_method.name | string | да | Название метода доставки. |
| delivery_method.return_settings.contact_days | integer (int64) |  | Количество дней, за которое вы свяжетесь с покупателем. Параметр обязательный, если `return_method = COURIER`. |
| delivery_method.return_settings.post_office_zipcode | string |  | Индекс отделения Почты России для [«лёгкого возврата»](https://seller-edu.ozon.ru/rfbs/vozvraty/vozvraty#%C2%AB%D0%BB%D1%91%D0%B3%D0%BA%D0%B8%D0%B8-%D0%B2%D0%BE%D0%B7%D0%B2%D1%80%D0%B0%D1%82%C2%BB-%D0%BF%D0%BE%D1%87%D1%82%D0%BE%D0%B8-%D1%80%D0%BE%D1%81%D1%81%D0%B8%D0%B8). |
| delivery_method.return_settings.return_method | object (v1WarehouseERFBSNonIntegratedCreateRequestDeliveryMethodReturnSettingsReturnMethodEnum) | да |  |
| delivery_method.return_settings.transport_company_name | string |  | Название транспортной компании, если способ возврата `TRANSPORT_COMPANY`. |
| min_order_value | integer (int64) |  | Минимальная стоимость заказа в рублях. |
| name | string | да | Название склада. |
| phone | string | да | Номер телефона склада. |
| timetable_warehouse.holidays | array<v1WarehouseERFBSNonIntegratedCreateRequestHolidays> |  | Выходные дни склада. |
| timetable_warehouse.holidays[].day | string |  | День в формате `YYYY-MM-DD`. |
| timetable_warehouse.holidays[].from | string |  | Время начала выходного дня в формате `HH:MM`. |
| timetable_warehouse.holidays[].to | string |  | Время окончания выходного дня в формате `HH:MM`. |
| timetable_warehouse.working_days | array<v1WarehouseERFBSNonIntegratedCreateRequestWorkingDays> | да | Рабочие дни склада. |
| timetable_warehouse.working_days[].day | object (v1WarehouseERFBSNonIntegratedCreateRequestWorkingDaysDayEnum) | да |  |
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
