---
spec: seller
path: /v1/seller/ozon-logistics/info
method: POST
operation_id: SellerAPI_SellerOzonLogisticsInfo
tags: [SellerInfo]
deprecated: false
---

# POST /v1/seller/ozon-logistics/info

**operationId:** `SellerAPI_SellerOzonLogisticsInfo`  
**Теги:** SellerInfo  
**Статус:** актуален

**Информация о подключении Ozon Доставки**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Информация о подключении Ozon Доставки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| available_schemas | array<SellerOzonLogisticsInfoResponseAvailableSchemasEnum> |  | Тип доступной схемы: - `UNKNOWN` — не определён, - `FBO`, - `FBS`. |
| available_schemas | array<SellerOzonLogisticsInfoResponseAvailableSchemasEnum> |  | Тип доступной схемы: - `UNKNOWN` — не определён, - `FBO`, - `FBS`. |
| ozon_logistics_enabled | boolean |  | `true`, если Ozon Доставка подключена. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
