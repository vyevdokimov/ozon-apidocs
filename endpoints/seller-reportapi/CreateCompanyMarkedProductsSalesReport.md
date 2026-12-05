---
spec: seller
path: /v1/report/marked-products-sales/create
method: POST
operation_id: CreateCompanyMarkedProductsSalesReport
tags: [ReportAPI]
deprecated: false
---

# POST /v1/report/marked-products-sales/create

**operationId:** `CreateCompanyMarkedProductsSalesReport`  
**Теги:** ReportAPI  
**Статус:** актуален

**Сгенерировать отчёт по продажам товаров с маркировкой**

В одном отчёте вы можете получить не больше 50 000 кодов маркировки. Чтобы получить остальные данные, уменьшите период формирования отчёта.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ReportMarkedProductsSalesCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date.from | string | да | Дата начала отчётного периода в формате `YYYY-MM-DD`. |
| date.to | string | да | Дата окончания отчётного периода в формате `YYYY-MM-DD`. |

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
