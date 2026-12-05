---
spec: seller
path: /v1/supply-order/details
method: POST
operation_id: SupplyOrderAPI_SupplyOrderDetails
tags: [FBO]
deprecated: false
---

# POST /v1/supply-order/details

**operationId:** `SupplyOrderAPI_SupplyOrderDetails`  
**Теги:** FBO  
**Статус:** актуален

**Получить подробную информацию о заявке на поставку**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SupplyOrderDetailsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| order_id | integer (int64) | да | Идентификатор заявки на поставку. |

## Ответы

### 200 — Подробная информация о заявке

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| created_date | string (date-time) |  | Дата создания заявки на поставку. |
| data_filling_deadline_utc | string (date-time) |  | Время в секундах, оставшееся на заполнение данных по поставке. Только для заявок с вРЦ. |
| dropoff_warehouse_id | integer (int64) |  | Идентификатор пункта отгрузки. |
| order_id | integer (int64) |  | Идентификатор заявки на поставку. |
| order_number | string |  | Номер заявки на поставку. |
| order_tags.is_econom | boolean |  | `true`, если в заявке на поставку есть товары «Суперэконом». |
| order_tags.is_super_fbo | boolean |  | `true`, если продавец подключён к Super-поставкам. |
| order_tags.is_virtual | boolean |  | `true`, если заявка на поставку виртуальная. |
| order_tags.original_supply_id | integer (int64) |  | Идентификатор исходной поставки. |
| order_tags.product_super_fbo | boolean |  | `true`, если в заявке на поставку есть Super-товары. |
| state | object (SupplyOrderDetailsResponseOrderStateEnum) |  |  |
| state_updated_date | string (date-time) |  | Дата обновления статуса заявки на поставку. |
| supplies | array<SupplyOrderDetailsResponseSupply> |  | Информация о поставках. |
| supplies[].cancellation_allowability.can_not_set_reasons | array<CancellationAllowabilityCanNotCancelSupplyReasonEnum> |  | Причина, почему нельзя отменить поставку: - `UNSPECIFIED` — не определена; - `INVALID_SUPPLY_STATE` — некорректный статус поставки; - `SUPPLY_IS_VIRTUAL` — поставка виртуальная; - `SUPPLY_HAS_ACTIVE_UTD` — у поставки есть активный УПД; - `SUPPLY_DOES_NOT_BELONG_TO_COMPANY` — поставка не принадлежит продавцу; - `PICKUP_SUPPLY_IS_LOCKED_DOWN` — заблокировано редактирование поставки; - `UNDEFINED` — неизвестная. |
| supplies[].cancellation_allowability.can_set | boolean |  | `true`, если поставку можно отменить. |
| supplies[].content.bundle_id | string |  | Идентификатор товарного состава. |
| supplies[].content.can_not_set_reasons | array<ContentCanNotEditSupplyContentReasonEnum> |  | Причина, почему нельзя изменить товарный состав поставки: - `UNSPECIFIED` — не определена; - `INCORRECT_SUPPLY_STATE` — некорректный статус поставки; - `DEADLINE` — поставка просрочена; - `UTD_IS_UPLOADED` — УПД загружен; - `STORAGE_WAREHOUSE_IS_NOT_WMS` — некорректный склад хранения; - `CONTRACT_IS_NOT_VALID_FOR_HANDLING_ORDERS` — недействительный договор для обработки заявок на поставку; - `SUPPLY_IS_VIRTUAL` — поставка виртуальная; - `SUPPLY_DOES_NOT_BELONG_TO_COMPANY` — поставка не принадлежит продавцу; - `UNDEFINED` — неизвестная. |
| supplies[].content.can_set | boolean |  | `true`, если можно изменить товарный состав поставки. |
| supplies[].ettn_info.contains_valid | boolean |  | `true`, если электронная ТТН действительная. |
| supplies[].ettn_info.is_required | boolean |  | `true`, если для поставки нужна электронная ТТН. |
| supplies[].ettn_info.is_uploaded | boolean |  | `true`, если электронная ТТН загружена. |
| supplies[].is_crossdock | boolean |  | `true`, если поставка кросс-докинг. |
| supplies[].overdue_reason | object (SupplyOverdueReasonEnum) |  |  |
| supplies[].storage_warehouse.address | string |  | Адрес склада хранения. |
| supplies[].storage_warehouse.arrival_date | string (date-time) |  | Дата прибытия на склад хранения. |
| supplies[].storage_warehouse.name | string |  | Название склада хранения. |
| supplies[].storage_warehouse.warehouse_id | integer (int64) |  | Идентификатор склада хранения. |
| supplies[].macrolocal_cluster_id | integer (int64) |  | Идентификатор кластера размещения. |
| supplies[].supply_id | integer (int64) |  | Идентификатор поставки. |
| supplies[].supply_state | object (SupplyStateEnum) |  |  |
| supplies[].supply_tags.is_ettn_required | boolean |  | `true`, если для поставки нужна электронная ТТН. |
| supplies[].supply_tags.is_evsd_required | boolean |  | `true`, если в поставке есть товары с сертификацией в системе «Меркурий». |
| supplies[].supply_tags.is_jewelry | boolean |  | `true`, если в поставке есть ювелирные товары. |
| supplies[].supply_tags.is_marking_possible | boolean |  | `true`, если в поставке есть товары, для которых возможна маркировка. |
| supplies[].supply_tags.is_marking_required | boolean |  | `true`, если в поставке есть товары, для которых маркировка обязательна. |
| supplies[].supply_tags.is_utd | boolean |  | `true`, если для поставки нужно передать УПД. |
| timeslot.can_not_set_reasons | array<TimeslotCanNotSetTimeslotReasonEnum> |  | Причина, почему нельзя выбрать интервал поставки: - `UNSPECIFIED` — не определена; - `INVALID_ORDER_STATE` — нельзя установить таймслот в заявке с текущим статусом; - `ORDER_IS_VIRTUAL` — заявка на поставку виртуальная; - `SET_TIMESLOT_DEADLINE_EXCEED` — время установки таймслота истекло; - `ORDER_DOES_NOT_BELONG_TO_COMPANY` — заявка на поставку не принадлежит продавцу; - `UNDEFINED` — неизвестная. |
| timeslot.can_not_set_reasons | array<TimeslotCanNotSetTimeslotReasonEnum> |  | Причина, почему нельзя выбрать интервал поставки: - `UNSPECIFIED` — не определена; - `INVALID_ORDER_STATE` — нельзя установить таймслот в заявке с текущим статусом; - `ORDER_IS_VIRTUAL` — заявка на поставку виртуальная; - `SET_TIMESLOT_DEADLINE_EXCEED` — время установки таймслота истекло; - `ORDER_DOES_NOT_BELONG_TO_COMPANY` — заявка на поставку не принадлежит продавцу; - `UNDEFINED` — неизвестная. |
| timeslot.can_set | boolean |  | `true`, если можно изменить интервал поставки. |
| timeslot.value.timeslot.from | string (date-time) |  | Дата и время начала интервала. |
| timeslot.value.timeslot.to | string (date-time) |  | Дата и время окончания интервала. |
| timeslot.value.timezone_info.iana_name | string |  | Название часового пояса. |
| timeslot.value.timezone_info.offset | string |  | Смещение часового пояса от UTC-0 в секундах. |
| vehicle.can_not_set_reasons | array<VehicleCanNotSetVehicleReasonEnum> |  | Причина, почему нельзя указать или изменить информацию о водителе или машине: - `UNSPECIFIED` — не определена; - `INVALID_ORDER_STATE` — нельзя установить информацию о машине в текущем статусе заявки; - `VEHICLE_NOT_REQUIRED` — не обязательно указывать машину; - `ORDER_DOES_NOT_BELONG_TO_COMPANY` — заявка на поставку не принадлежит продавцу; - `UNDEFINED` — неизвестная. |
| vehicle.can_not_set_reasons | array<VehicleCanNotSetVehicleReasonEnum> |  | Причина, почему нельзя указать или изменить информацию о водителе или машине: - `UNSPECIFIED` — не определена; - `INVALID_ORDER_STATE` — нельзя установить информацию о машине в текущем статусе заявки; - `VEHICLE_NOT_REQUIRED` — не обязательно указывать машину; - `ORDER_DOES_NOT_BELONG_TO_COMPANY` — заявка на поставку не принадлежит продавцу; - `UNDEFINED` — неизвестная. |
| vehicle.can_set | boolean |  | `true`, если можно изменить информацию о водителе или машине. |
| vehicle.value.driver_is_deleted | boolean |  | `true`, если информация о водителе удалена. |
| vehicle.value.driver_name | string |  | Имя водителя. |
| vehicle.value.driver_phone | string |  | Телефон водителя. |
| vehicle.value.vehicle_is_deleted | boolean |  | `true`, если информация о машине удалена. |
| vehicle.value.vehicle_model | string |  | Модель машины. |
| vehicle.value.vehicle_number | string |  | Номер машины. |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
