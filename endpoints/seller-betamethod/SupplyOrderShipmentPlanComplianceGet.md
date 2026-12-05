---
spec: seller
path: /v1/supply-order/shipment-plan-compliance/get
method: POST
operation_id: SupplyOrderShipmentPlanComplianceGet
tags: [BetaMethod]
deprecated: false
---

# POST /v1/supply-order/shipment-plan-compliance/get

**operationId:** `SupplyOrderShipmentPlanComplianceGet`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить информацию о выполнении плана отгрузок**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2383-Novyi-metod-dlia-polucheniia-informatsii-o-sobliudenii-plana-otgruzok/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Информация о выполнении плана отгрузок

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| compliance_rate_percent | integer (int32) |  | Процент выполнения плана отгрузок. |
| interval_days | integer (int32) |  | Период в днях, за который рассчитывается процент выполнения плана. |
| min_compliance_percent | integer (int32) |  | Минимальный процент выполнения плана отгрузок. Если процент выполнения плана ниже этого значения, применим ограничения из параметра `restrictions`. |
| rate_details.max_total_quantity_sum | integer (int64) |  | Количество товаров, которые продавец добавил в поставки после их создания. Учитываются поставки, отгруженные за период расчёта. |
| rate_details.total_quantity_sum | integer (int64) |  | Количество товаров в поставках, отгруженных за период расчёта. |
| restrictions.is_restriction_active | boolean |  | `true`, если ограничение действует. |
| restrictions.max_total_quantity_to_supply.applicability | object (supply_order.v1.SupplyOrderShipmentPlanComplianceGetResponse.Restrictions.MaxTotalQuantityToSupply.Applicability.Enum) |  |  |
| restrictions.max_total_quantity_to_supply.limit | integer (int64) |  | Количество единиц товара, которое доступно для отгрузки в кластеры. |
| restrictions.timeslot_change.applicability | object (supply_order.v1.SupplyOrderShipmentPlanComplianceGetResponse.Restrictions.TimeslotChange.Applicability.Enum) |  |  |
| restrictions.timeslot_change.change_limit | integer (int32) |  | Количество изменений таймслота, которое доступно для поставки. |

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
