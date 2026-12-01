---
spec: seller
path: /v1/finance/compensation
method: POST
operation_id: ReportAPI_GetCompensationReport
tags: [FinanceAPI]
deprecated: false
---

# POST /v1/finance/compensation

**operationId:** `ReportAPI_GetCompensationReport`  
**Теги:** FinanceAPI  
**Статус:** актуален

**Отчёт о компенсациях**

Метод для получения отчёта о компенсациях. Соответствует отчёту из раздела **Финансы → Документы → Компенсации и прочие начисления** в личном кабинете.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1GetCompensationReportRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date | string | да | Отчётный период в формате `YYYY-MM`. |
| language | object (compensationReportLanguage) |  |  |

## Ответы

### 200 — Отчёт о компенсациях

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.code | string |  | Уникальный идентификатор отчёта. Чтобы получить отчёт, передайте это значение в метод [/v1/report/info](#operation/ReportAPI_ReportInfo). |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
