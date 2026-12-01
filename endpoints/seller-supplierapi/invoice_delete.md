---
spec: seller
path: /v1/invoice/delete
method: POST
operation_id: invoice_delete
tags: [SupplierAPI]
deprecated: false
---

# POST /v1/invoice/delete

**operationId:** `invoice_delete`  
**Теги:** SupplierAPI  
**Статус:** актуален

**Удалить ссылку на счёт-фактуру**

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1InvoiceDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления. |

## Ответы

### 200 — Ссылка удалена

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | boolean |  | Результат работы метода. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
