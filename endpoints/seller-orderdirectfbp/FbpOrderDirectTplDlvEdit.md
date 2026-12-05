---
spec: seller
path: /v1/fbp/order/direct/tpl-dlv/edit
method: POST
operation_id: FbpOrderDirectTplDlvEdit
tags: [OrderDirectFBP]
deprecated: false
---

# POST /v1/fbp/order/direct/tpl-dlv/edit

**operationId:** `FbpOrderDirectTplDlvEdit`  
**Теги:** OrderDirectFBP  
**Статус:** актуален

**Обновить информацию о доставке сторонней транспортной компанией**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `fbp.v1.FbpOrderDirectTplDlvEditRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| row_version | integer (int64) | да | Идентификатор актуальной версии черновика. |
| supply_id | string | да | Идентификатор заявки на поставку. |
| tracking_number | string | да | Трек-номер отправления. |
| transport_company_name | string | да | Название транспортной компании. |

## Ответы

### 200 — Информация обновлена

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error.order_errors | array<fbp.v1.OrderValidationError.ErrorType> |  | Тип ошибки: - `DELIVERY_DRIVER_NAME_LENGTH_MAXIMUM_REACHED` — превышена длина ФИО водителя; - `DELIVERY_VEHICLE_GENRE_LENGTH_MAXIMUM_REACHED` — превышена длина типа автомобиля; - `DELIVERY_VEHICLE_REGISTRATION_PLATE_LENGTH_MAXIMUM_REACHED` — превышена длина номера автомобиля; - `DELIVERY_TPL_NAME_LENGTH_MAXIMUM_REACHED` — превышена длина названия сторонней транспортной компании; - `DELIVERY_TRACKING_NUMBER_LENGTH_MAXIMUM_REACHED` — превышена длина трек-номера; - `DELIVERY_DRIVER_NAME_EMPTY` — ФИО водителя не указано; - `DELIVERY_VEHICLE_GENRE_EMPTY` — тип автомобиля не указан; - `DELIVERY_VEH… |
| error.order_errors | array<fbp.v1.OrderValidationError.ErrorType> |  | Тип ошибки: - `DELIVERY_DRIVER_NAME_LENGTH_MAXIMUM_REACHED` — превышена длина ФИО водителя; - `DELIVERY_VEHICLE_GENRE_LENGTH_MAXIMUM_REACHED` — превышена длина типа автомобиля; - `DELIVERY_VEHICLE_REGISTRATION_PLATE_LENGTH_MAXIMUM_REACHED` — превышена длина номера автомобиля; - `DELIVERY_TPL_NAME_LENGTH_MAXIMUM_REACHED` — превышена длина названия сторонней транспортной компании; - `DELIVERY_TRACKING_NUMBER_LENGTH_MAXIMUM_REACHED` — превышена длина трек-номера; - `DELIVERY_DRIVER_NAME_EMPTY` — ФИО водителя не указано; - `DELIVERY_VEHICLE_GENRE_EMPTY` — тип автомобиля не указан; - `DELIVERY_VEH… |
| is_error | boolean |  | `true`, если есть ошибка. |
| row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
