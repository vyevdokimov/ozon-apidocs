---
spec: seller
path: /v1/finance/document-b2b-sales
method: POST
operation_id: ReportAPI_CreateDocumentB2BSalesReport
tags: [FinanceAPI]
deprecated: false
---

# POST /v1/finance/document-b2b-sales

**operationId:** `ReportAPI_CreateDocumentB2BSalesReport`  
**Теги:** FinanceAPI  
**Статус:** актуален

**Реестр продаж юридическим лицам**

Используйте метод, чтобы получить отчёт по продажам юридическим лицам. Соответствует разделу **Финансы → Документы → Реестр продаж юр. лицам** в личном кабинете.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1CreateDocumentB2BSalesReportRequest`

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
