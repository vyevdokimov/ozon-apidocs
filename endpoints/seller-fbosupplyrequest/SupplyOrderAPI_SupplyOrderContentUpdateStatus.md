---
spec: seller
path: /v1/supply-order/content/update/status
method: POST
operation_id: SupplyOrderAPI_SupplyOrderContentUpdateStatus
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/supply-order/content/update/status

**operationId:** `SupplyOrderAPI_SupplyOrderContentUpdateStatus`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Информация о статусе редактирования товарного состава**

Метод для получения статуса редактирования товарного состава.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1SupplyOrderContentUpdateStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| operation_id | string | да | Идентификатор операции. |

## Ответы

### 200 — Статус редактирования

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_details.backup_supply_id | integer (int64) |  | Идентификатор резервной поставки в кластер, которая была создана ранее. |
| error_details.code | array<supply_order.v1.SupplyOrderContentUpdateStatusResponse.ErrorDetails.ErrorDetailsCode.Enum> |  | Код ошибки: - `SHIPMENT_PLANNING_DISCIPLINE_CLUSTER_LIMIT_EXCEEDED` — превышен лимит на изменение товаров в поставке; - `SHIPMENT_PLANNING_DISCIPLINE_CLUSTER_BACKUP_SUPPLY_ALREADY_USED` — превышен лимит на обновление товарного состава поставок. |
| error_details.code | array<supply_order.v1.SupplyOrderContentUpdateStatusResponse.ErrorDetails.ErrorDetailsCode.Enum> |  | Код ошибки: - `SHIPMENT_PLANNING_DISCIPLINE_CLUSTER_LIMIT_EXCEEDED` — превышен лимит на изменение товаров в поставке; - `SHIPMENT_PLANNING_DISCIPLINE_CLUSTER_BACKUP_SUPPLY_ALREADY_USED` — превышен лимит на обновление товарного состава поставок. |
| error_details.items_quantity_limit | integer (int64) |  | Доступный лимит на изменение товаров в поставке. |
| errors | array<v1SupplyOrderContentUpdateStatusResponseErrorEnum> |  | Список ошибок при редактировании товарного состава: - `INVALID_DRAFT_BUNDLE_ID`, `SOME_SERVICE_ERROR` — ошибка при редактировании поставки. - `HAS_UTD` — документы в системе ЭДО не удалены. Аннулируйте документы в системе ЭДО. Когда отредактируете состав, сформируйте и подпишите новые документы. - `ORDER_SKU_LIMIT` — количество товаров в поставке должно быть меньше или равно 5000. - `SAME_SKU` — товарный состав поставки остался прежним. - `SUPPLY_LOCKED` — обновление товарного состава в процессе, попробуйте позже. - `INBOUND_NO_CAPACITY` — на складе недостаточно места для поставки. - `INBOUND… |
| errors | array<v1SupplyOrderContentUpdateStatusResponseErrorEnum> |  | Список ошибок при редактировании товарного состава: - `INVALID_DRAFT_BUNDLE_ID`, `SOME_SERVICE_ERROR` — ошибка при редактировании поставки. - `HAS_UTD` — документы в системе ЭДО не удалены. Аннулируйте документы в системе ЭДО. Когда отредактируете состав, сформируйте и подпишите новые документы. - `ORDER_SKU_LIMIT` — количество товаров в поставке должно быть меньше или равно 5000. - `SAME_SKU` — товарный состав поставки остался прежним. - `SUPPLY_LOCKED` — обновление товарного состава в процессе, попробуйте позже. - `INBOUND_NO_CAPACITY` — на складе недостаточно места для поставки. - `INBOUND… |
| new_bundle_id | string |  | Идентификатор нового товарного состава поставки. |
| status | object (SupplyOrderContentUpdateStatusResponseStatusEnum) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
