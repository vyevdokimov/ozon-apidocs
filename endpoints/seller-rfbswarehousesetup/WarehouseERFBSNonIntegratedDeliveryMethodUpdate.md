---
spec: seller
path: /v1/warehouse/erfbs/non-integrated/delivery-method/update
method: POST
operation_id: WarehouseERFBSNonIntegratedDeliveryMethodUpdate
tags: [rFBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/erfbs/non-integrated/delivery-method/update

**operationId:** `WarehouseERFBSNonIntegratedDeliveryMethodUpdate`  
**Теги:** rFBSWarehouseSetup  
**Статус:** актуален

**Обновить метод доставки «Вы или сторонняя служба»**

[Подробнее о схеме rFBS Express](https://seller-edu.ozon.ru/rfbs/scheme-of-work/rfbs-express#%D1%87%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-realfbs-express)

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseERFBSNonIntegratedDeliveryMethodUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| courier_cutoff | integer (int64) | да | Скорость отгрузки. |
| cut_in | integer (int64) | да | Время сборки. |
| delivery_method_id | integer (int64) | да | Идентификатор метода доставки. |
| name | string | да | Название метода доставки. |
| return_settings.contact_days | integer (int64) |  | Количество дней, за которое вы свяжетесь с покупателем. Параметр обязательный, если `return_method = COURIER`. |
| return_settings.post_office_zipcode | string |  | Индекс отделения Почты России. |
| return_settings.return_method | object (v1WarehouseERFBSNonIntegratedDeliveryMethodUpdateRequestReturnSettingsReturnMethodEnum) | да |  |
| return_settings.transport_company_name | string |  | Название транспортной компании. Параметр обязательный, если `return_method = TRANSPORT_COMPANY`. |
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
