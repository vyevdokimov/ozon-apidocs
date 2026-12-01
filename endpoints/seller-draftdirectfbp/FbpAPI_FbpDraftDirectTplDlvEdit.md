---
spec: seller
path: /v1/fbp/draft/direct/tpl-dlv/edit
method: POST
operation_id: FbpAPI_FbpDraftDirectTplDlvEdit
tags: [DraftDirectFBP]
deprecated: false
---

# POST /v1/fbp/draft/direct/tpl-dlv/edit

**operationId:** `FbpAPI_FbpDraftDirectTplDlvEdit`  
**Теги:** DraftDirectFBP  
**Статус:** актуален

**Редактировать черновик поставки со способом доставки сторонней транспортной компанией**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpDraftDirectTplDlvEditRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| row_version | integer (int64) | да | Идентификатор актуальной версии черновика. |
| supply_id | string | да | Идентификатор поставки. |
| tracking_number | string | да | Трек-номер отправления. |
| transport_company_name | string | да | Название транспортной компании. |

## Ответы

### 200 — Черновик изменён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error.errors | array<v1OrderDraftValidationErrorErrorType> |  | Тип ошибки: - `ERROR_TYPE_UNSPECIFIED` — не определён; - `ORDER_DRAFT_LOCKED` — черновик заблокирован; - `DELIVERY_DRIVER_NAME_LENGTH_MAXIMUM_REACHED` — превышена длина имени водителя; - `DELIVERY_VEHICLE_GENRE_LENGTH_MAXIMUM_REACHED` — превышена длина типа автомобиля; - `DELIVERY_VEHICLE_REGISTRATION_PLATE_LENGTH_MAXIMUM_REACHED` — превышена длина номера автомобиля; - `DELIVERY_TPL_NAME_LENGTH_MAXIMUM_REACHED` — превышена длина имени стороннего перевозчика; - `DELIVERY_TRACKING_NUMBER_LENGTH_MAXIMUM_REACHED` — превышена длина номера отслеживания; - `DELIVERY_DRIVER_NAME_EMPTY` — ФИО водителя… |
| error.errors | array<v1OrderDraftValidationErrorErrorType> |  | Тип ошибки: - `ERROR_TYPE_UNSPECIFIED` — не определён; - `ORDER_DRAFT_LOCKED` — черновик заблокирован; - `DELIVERY_DRIVER_NAME_LENGTH_MAXIMUM_REACHED` — превышена длина имени водителя; - `DELIVERY_VEHICLE_GENRE_LENGTH_MAXIMUM_REACHED` — превышена длина типа автомобиля; - `DELIVERY_VEHICLE_REGISTRATION_PLATE_LENGTH_MAXIMUM_REACHED` — превышена длина номера автомобиля; - `DELIVERY_TPL_NAME_LENGTH_MAXIMUM_REACHED` — превышена длина имени стороннего перевозчика; - `DELIVERY_TRACKING_NUMBER_LENGTH_MAXIMUM_REACHED` — превышена длина номера отслеживания; - `DELIVERY_DRIVER_NAME_EMPTY` — ФИО водителя… |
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
