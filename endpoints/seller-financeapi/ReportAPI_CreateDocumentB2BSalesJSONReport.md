---
spec: seller
path: /v1/finance/document-b2b-sales/json
method: POST
operation_id: ReportAPI_CreateDocumentB2BSalesJSONReport
tags: [FinanceAPI]
deprecated: false
---

# POST /v1/finance/document-b2b-sales/json

**operationId:** `ReportAPI_CreateDocumentB2BSalesJSONReport`  
**Теги:** FinanceAPI  
**Статус:** актуален

**Реестр продаж юридическим лицам в JSON-формате**

Используйте метод, чтобы получить отчёт по продажам юридическим лицам в JSON-формате. Соответствует разделу **Финансы → Документы → Реестр продаж юр. лицам** в личном кабинете.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1CreateDocumentB2BSalesJSONReportRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date | string | да | Отчётный период в формате `YYYY-MM`. Отчёт доступен до января 2019 включительно. |

## Ответы

### 200 — Отчёт в JSON-формате

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_from | string |  | Дата начала отчётного периода в формате `YYYY-MM-DD`. |
| date_to | string |  | Дата окончания отчётного периода в формате `YYYY-MM-DD`. |
| invoices | array<CreateDocumentB2BSalesJSONReportResponseLegalSaleInvoice> |  | Список счетов-фактур. |
| invoices[].buyer_info.name | string |  | Название компании. |
| invoices[].buyer_info.address | string |  | Юридический адрес. |
| invoices[].buyer_info.inn | string |  | ИНН. |
| invoices[].buyer_info.kpp | string |  | КПП. |
| invoices[].currency | string |  | Валюта. |
| invoices[].currency_code | integer (int32) |  | Код валюты. |
| invoices[].info | object (CreateDocumentB2BSalesJSONReportResponseInvoiceInfo) |  | Информация о счёте-фактуре. |
| invoices[].info.date | string |  | Дата счёта-фактуры продавца в формате `YYYY-MM-DD`. |
| invoices[].info.number | string |  | Номер счёта-фактуры продавца. |
| invoices[].info.status | string |  | Статус УКД или УПД. |
| invoices[].info.type | object (CreateDocumentB2BSalesJSONReportResponseInvoiceInfoType) |  |  |
| invoices[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| invoices[].operations | array<CreateDocumentB2BSalesJSONReportResponseLegalSaleOperation> |  | Список операций. |
| invoices[].operations | array<CreateDocumentB2BSalesJSONReportResponseLegalSaleOperation> |  | Список операций. |
| invoices[].product_name | string |  | Название товара. |
| invoices[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| invoices[].unit_code | integer (int32) |  | Код условного обозначения. |
| invoices[].unit_name | string |  | Условное обозначение. |
| seller_info.company_name | string |  | Название компании. |
| seller_info.inn | string |  | ИНН. |
| seller_info.kpp | string |  | КПП. |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
