---
spec: seller
path: /v1/returns/settings/utilization/info
method: POST
operation_id: UtilizationInfo
tags: [ReturnsAPI]
deprecated: false
---

# POST /v1/returns/settings/utilization/info

**operationId:** `UtilizationInfo`  
**Теги:** ReturnsAPI  
**Статус:** актуален

**Получить настройки автоутилизации**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Настройки автоутилизации

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| min_price.amount | string |  | Сумма. |
| min_price.currency | string |  | Валюта. |
| utilization_settings.utilization_price.amount | string |  | Сумма. |
| utilization_settings.utilization_price.currency | string |  | Валюта. |
| utilization_settings.utilization_price_defects.amount | string |  | Сумма. |
| utilization_settings.utilization_price_defects.currency | string |  | Валюта. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
