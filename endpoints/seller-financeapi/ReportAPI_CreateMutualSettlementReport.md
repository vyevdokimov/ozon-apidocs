---
spec: seller
path: /v1/finance/mutual-settlement
method: POST
operation_id: ReportAPI_CreateMutualSettlementReport
tags: [FinanceAPI]
deprecated: false
---

# POST /v1/finance/mutual-settlement

**operationId:** `ReportAPI_CreateMutualSettlementReport`  
**Теги:** FinanceAPI  
**Статус:** актуален

**Отчёт о взаиморасчётах**

Используйте метод, чтобы получить отчёт о взаиморасчётах. Соответствует разделу **Финансы → Документы → Аналитические отчёты → Отчёт о взаиморасчётах** в личном кабинете.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1CreateMutualSettlementReportRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date | string | да | Отчётный период в формате `YYYY-MM`. |
| language | object (commonLanguage) |  |  |

## Ответы

### 200 — Результат запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.code | string |  | Уникальный идентификатор отчёта. По нему вы можете получить отчёт в течение 3 дней после запроса. Чтобы получить отчёт, передайте это значение в метод [/v1/report/info](#operation/ReportAPI_ReportInfo). |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
