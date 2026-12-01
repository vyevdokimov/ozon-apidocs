---
spec: seller
path: /v2/invoice/create-or-update
method: POST
operation_id: InvoiceAPI_InvoiceCreateOrUpdateV2
tags: [SupplierAPI]
deprecated: false
---

# POST /v2/invoice/create-or-update

**operationId:** `InvoiceAPI_InvoiceCreateOrUpdateV2`  
**Теги:** SupplierAPI  
**Статус:** актуален

**Создать или изменить счёт-фактуру**

Создание или изменение таможенного счёта-фактуры для возврата НДС продавцам из Турции. Вы можете создать счёт-фактуру только для отправлений в статусах `awaiting_approve` или `awaiting_packaging`.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v2InvoiceCreateOrUpdateV2Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date | string (date-time) | да | Дата счёта-фактуры. |
| hs_codes | array<v2HsCode> |  | HS-коды товаров. |
| hs_codes[].code | string |  | HS-код товара. |
| hs_codes[].sku | string |  | Идентификатор товара в системе Ozon — SKU. |
| number | string |  | Номер счёта-фактуры. Номер может содержать буквы и цифры, максимальная длина — 50 символов. |
| posting_number | string | да | Номер отправления. |
| price | number (double) |  | Стоимость, указанная в счёте-фактуре. Разделитель дробной части — точка, до двух знаков после точки. |
| price_currency | string |  | Валюта счёта-фактуры: - `USD` — доллар, - `EUR` — евро, - `TRY` — турецкая лира, - `CNY` — юань, - `RUB` — рубль, - `GBP` — фунт стерлингов. Значение по умолчанию — `USD`. |
| url | string | да | Ссылка на счёт-фактуру. Чтобы создать ссылку, используйте метод [v1/invoice/file/upload](#operation/invoice_upload). |

## Ответы

### 200 — Счёт-фактура создана или изменена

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
