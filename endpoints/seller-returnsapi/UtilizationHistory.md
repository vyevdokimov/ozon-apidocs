---
spec: seller
path: /v1/returns/settings/utilization/history
method: POST
operation_id: UtilizationHistory
tags: [ReturnsAPI]
deprecated: false
---

# POST /v1/returns/settings/utilization/history

**operationId:** `UtilizationHistory`  
**Теги:** ReturnsAPI  
**Статус:** актуален

**Получить историю изменений автоутилизации**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — История изменений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| history | array<ReturnsSettingsUtilizationHistoryResponseHistory> |  | История изменений. |
| history[].descriptions | array<string> |  | Описание события. |
| history[].updated_at | string (date-time) |  | Дата обновления. |
| history[].user_name | string |  | Имя пользователя. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
