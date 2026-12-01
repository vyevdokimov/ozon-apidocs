---
spec: seller
path: /v1/invoice/file/upload
method: POST
operation_id: invoice_upload
tags: [SupplierAPI]
deprecated: false
---

# POST /v1/invoice/file/upload

**operationId:** `invoice_upload`  
**Теги:** SupplierAPI  
**Статус:** актуален

**Загрузка счёта-фактуры**

Доступные форматы: JPEG и PDF. Максимальный размер файла: 10 МБ.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1InvoiceFileUploadRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| base64_content | string | да | Счёт-фактура в кодировке Base64. |
| posting_number | string | да | Номер отправления. |

## Ответы

### 200 — Ссылка на счёт-фактуру

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| url | string |  | Ссылка на счёт-фактуру. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
