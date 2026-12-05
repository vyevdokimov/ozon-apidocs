---
spec: seller
path: /v1/delivery-method/return/settings/get
method: POST
operation_id: GetDeliveryMethodReturnSettingsV1
tags: [WarehouseAPI]
deprecated: false
---

# POST /v1/delivery-method/return/settings/get

**operationId:** `GetDeliveryMethodReturnSettingsV1`  
**Теги:** WarehouseAPI  
**Статус:** актуален

**Получить информацию по возвратным настройкам rFBS и rFBS Express**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetDeliveryMethodReturnSettingsV1Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| delivery_method_id | integer (int64) | да | Идентификатор способа доставки. Получите значение параметра методом [/v2/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodListV2). |

## Ответы

### 200 — Информация получена

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| settings.courier_details.contact_days | integer (int32) |  | Количество дней, за которое вы свяжетесь с покупателем для возврата. |
| settings.post_office_zipcode | string |  | Индекс отделения Почты России для [«лёгкого возврата»](https://seller-edu.ozon.ru/rfbs/vozvraty/vozvraty#«лёгкии-возврат»-почтои-россии). |
| settings.return_point.address | string |  | Адрес пункта возврата. |
| settings.return_point.address_coordinates.latitude | string |  | Широта. |
| settings.return_point.address_coordinates.longitude | string |  | Долгота. |
| settings.return_point.id | integer (int64) |  | Идентификатор пункта возврата. |
| settings.return_point.type | object (ReturnSettingReturnPointTypeEnum) |  |  |
| settings.return_point.working_days | array<ReturnSettingReturnPointWorkingDays> |  | Рабочие дни пункта возврата. |
| settings.return_point.working_days | array<ReturnSettingReturnPointWorkingDays> |  | Рабочие дни пункта возврата. |
| settings.transport_company_details.transport_company_names | array<string> |  | Название транспортной компании. |
| settings.transport_company_details.zipcode | string |  | Почтовый индекс транспортной компании. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
