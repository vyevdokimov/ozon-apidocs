---
spec: seller
path: /v2/invoice/get
method: POST
operation_id: invoice_getV2
tags: [SupplierAPI]
deprecated: false
---

# POST /v2/invoice/get

**operationId:** `invoice_getV2`  
**Теги:** SupplierAPI  
**Статус:** актуален

**Получить информацию о счёте-фактуре**

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1InvoiceGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления. |

## Ответы

### 200 — Информация о счёте-фактуре

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.date | string (date-time) |  | Дата загрузки счёта-фактуры. |
| result.file_url | string |  | Ссылка на счёт-фактуру. |
| result.hs_codes | array<v2HsCode> |  | HS-коды товаров. |
| result.hs_codes[].code | string |  | HS-код товара. |
| result.hs_codes[].sku | string |  | Идентификатор товара в системе Ozon — SKU. |
| result.number | string |  | Номер счёта-фактуры. |
| result.price | number (double) |  | Стоимость, указанная в счёте-фактуре. Разделитель дробной части — точка, до двух знаков после точки. Пример: `199.99`. |
| result.price_currency | string |  | Валюта счёта-фактуры: - `USD` — доллар, - `EUR` — евро, - `TRY` — турецкая лира, - `CNY` — юань, - `RUB` — рубль, - `GBP` — фунт стерлингов. Значение по умолчанию — `USD`. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
