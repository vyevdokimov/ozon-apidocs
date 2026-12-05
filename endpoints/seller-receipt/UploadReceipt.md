---
spec: seller
path: /v1/receipts/upload
method: POST
operation_id: UploadReceipt
tags: [Receipt]
deprecated: false
---

# POST /v1/receipts/upload

**operationId:** `UploadReceipt`  
**Теги:** Receipt  
**Статус:** актуален

**Загрузить чек**

Метод доступен продавцам, которые заключили договор с ТОО «ОЗОН Маркетплейс Казахстан».

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1UploadReceiptRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| content | string (byte) | да | Содержание файла в бинарном виде. |
| operation_type | string | да | Тип операции. Получите значение параметра методом [/v1/receipts/seller/list](#operation/ReceiptsSellerList). |
| parent_receipt_id | string |  | Идентификатор родительского чека. Передайте параметр с идентификатором чека, который нужно изменить. |
| posting_numbers | array<string> | да | Номера отправлений. |
| receipt_number | string | да | Номер чека. |
| type | object (v1UploadReceiptRequestTypeEnum) | да |  |

## Ответы

### 200 — Чек загружен

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| receipt_id | string |  | Идентификатор чека. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
