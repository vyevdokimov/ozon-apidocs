---
spec: seller
path: /v1/returns/settings/utilization/update
method: POST
operation_id: UtilizationUpdate
tags: [ReturnsAPI]
deprecated: false
---

# POST /v1/returns/settings/utilization/update

**operationId:** `UtilizationUpdate`  
**Теги:** ReturnsAPI  
**Статус:** актуален

**Обновить настройки автоутилизации**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ReturnsSettingsUtilizationUpdateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| utilization_price.enabled | boolean | да | `true`, если автоутилизация для товаров без дефектов включена. |
| utilization_price.value | integer (int64) |  | Значение цены. Параметр обязательный, если `enabled = true`. |
| utilization_price_defects.enabled | boolean | да | `true`, если автоутилизация для товаров с дефектами включена. |
| utilization_price_defects.value | integer (int64) |  | Значение цены. Параметр обязательный, если `enabled = true`. |

## Ответы

### 200 — Настройки обновлены


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
