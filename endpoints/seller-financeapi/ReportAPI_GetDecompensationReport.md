---
spec: seller
path: /v1/finance/decompensation
method: POST
operation_id: ReportAPI_GetDecompensationReport
tags: [FinanceAPI]
deprecated: false
---

# POST /v1/finance/decompensation

**operationId:** `ReportAPI_GetDecompensationReport`  
**Теги:** FinanceAPI  
**Статус:** актуален

**Отчёт о декомпенсациях**

Метод для получения отчёта о декомпенсациях. Соответствует отчёту из раздела **Финансы → Документы → Компенсации и прочие начисления** в личном кабинете.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1GetDecompensationReportRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date | string | да | Отчётный период в формате `YYYY-MM`. |
| language | object (compensationReportLanguage) |  |  |

## Ответы

### 200 — Отчёт о декомпенсациях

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
