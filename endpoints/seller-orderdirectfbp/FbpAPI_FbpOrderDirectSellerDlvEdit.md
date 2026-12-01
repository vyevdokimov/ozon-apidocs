---
spec: seller
path: /v1/fbp/order/direct/seller-dlv/edit
method: POST
operation_id: FbpAPI_FbpOrderDirectSellerDlvEdit
tags: [OrderDirectFBP]
deprecated: false
---

# POST /v1/fbp/order/direct/seller-dlv/edit

**operationId:** `FbpAPI_FbpOrderDirectSellerDlvEdit`  
**Теги:** OrderDirectFBP  
**Статус:** актуален

**Обновить информацию о доставке силами продавца**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpOrderDirectSellerDlvEditRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| driver_name | string | да | ФИО водителя. |
| row_version | integer (int64) | да | Идентификатор актуальной версии черновика. |
| supply_id | string | да | Идентификатор заявки на поставку. |
| vehicle_number | string | да | Номер автомобиля. |
| vehicle_type | string | да | Тип автомобиля. |

## Ответы

### 200 — Информация обновлена

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error.order_errors | array<v1OrderValidationErrorErrorType> |  | Тип ошибки: - `ERROR_TYPE_UNSPECIFIED` — не определён; - `DELIVERY_DRIVER_NAME_LENGTH_MAXIMUM_REACHED` — превышена длина ФИО водителя; - `DELIVERY_VEHICLE_GENRE_LENGTH_MAXIMUM_REACHED` — превышена длина типа автомобиля; - `DELIVERY_VEHICLE_REGISTRATION_PLATE_LENGTH_MAXIMUM_REACHED` — превышена длина номера автомобиля; - `DELIVERY_TPL_NAME_LENGTH_MAXIMUM_REACHED` — превышена длина названия стороннего перевозчика; - `DELIVERY_TRACKING_NUMBER_LENGTH_MAXIMUM_REACHED` — превышена длина трек-номера отслеживания; - `DELIVERY_DRIVER_NAME_EMPTY` — ФИО водителя не указано; - `DELIVERY_VEHICLE_GENRE_EMP… |
| error.order_errors | array<v1OrderValidationErrorErrorType> |  | Тип ошибки: - `ERROR_TYPE_UNSPECIFIED` — не определён; - `DELIVERY_DRIVER_NAME_LENGTH_MAXIMUM_REACHED` — превышена длина ФИО водителя; - `DELIVERY_VEHICLE_GENRE_LENGTH_MAXIMUM_REACHED` — превышена длина типа автомобиля; - `DELIVERY_VEHICLE_REGISTRATION_PLATE_LENGTH_MAXIMUM_REACHED` — превышена длина номера автомобиля; - `DELIVERY_TPL_NAME_LENGTH_MAXIMUM_REACHED` — превышена длина названия стороннего перевозчика; - `DELIVERY_TRACKING_NUMBER_LENGTH_MAXIMUM_REACHED` — превышена длина трек-номера отслеживания; - `DELIVERY_DRIVER_NAME_EMPTY` — ФИО водителя не указано; - `DELIVERY_VEHICLE_GENRE_EMP… |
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
