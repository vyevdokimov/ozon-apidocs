---
spec: seller
path: /v1/receipts/get
method: POST
operation_id: GetReceipt
tags: [Receipt]
deprecated: false
---

# POST /v1/receipts/get

**operationId:** `GetReceipt`  
**Теги:** Receipt  
**Статус:** актуален

**Получить чек в формате PDF**

Метод доступен продавцам, которые заключили договор с ТОО «ОЗОН Маркетплейс Казахстан».

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetReceiptRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| receipt_id | string | да | Идентификатор чека. Получите значение параметра методом [/v1/receipts/seller/list](#operation/ReceiptsSellerList). |

## Ответы

### 200 — Чек

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| content | string (byte) |  | PDF-файл с чеком в бинарном виде. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
