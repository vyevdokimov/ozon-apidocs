---
spec: seller
path: /v1/report/placement/by-supplies/create
method: POST
operation_id: CreatePlacementBySuppliesReport
tags: [ReportAPI]
deprecated: false
---

# POST /v1/report/placement/by-supplies/create

**operationId:** `CreatePlacementBySuppliesReport`  
**Теги:** ReportAPI  
**Статус:** актуален

**Получить отчёт о стоимости размещения по поставкам**

Соответствует разделу **FBO → Стоимость размещения** в личном кабинете. Отчёт можно получить не больше 5 раз в день.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1CreatePlacementBySuppliesReportRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_from | string | да | Дата начала отчётного периода в формате `YYYY-MM-DD`. |
| date_to | string | да | Дата окончания отчётного периода в формате `YYYY-MM-DD`. Максимальный период — 31 день. |

## Ответы

### 200 — Отчёт о стоимости размещения

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | string |  | Уникальный идентификатор отчёта. Чтобы получить отчёт, передайте это значение в метод [/v1/report/info](#operation/ReportAPI_ReportInfo). |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
