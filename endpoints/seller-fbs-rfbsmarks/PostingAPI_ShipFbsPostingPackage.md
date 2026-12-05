---
spec: seller
path: /v4/posting/fbs/ship/package
method: POST
operation_id: PostingAPI_ShipFbsPostingPackage
tags: [FBS&rFBSMarks]
deprecated: false
---

# POST /v4/posting/fbs/ship/package

**operationId:** `PostingAPI_ShipFbsPostingPackage`  
**Теги:** FBS&rFBSMarks  
**Статус:** актуален

**Частичная сборка отправления (версия 4)**

Ответ с кодом 200 не гарантирует успешную сборку отправления. Используйте метод /v3/posting/fbs/get , чтобы проверить, что отправление собрано. Если в ответе указан result.substatus = ship_failed , повторите сборку отправления. Если в запросе передать часть товаров из отправления, метод разделит первичное отправление на две части. В первичном несобранном отправлении останется часть товаров, которую не передали в запросе. По умолчанию статус созданных отправлений `awaiting_packaging` — ожидает сборки. Статус изначального отправления изменится только после изменения статуса отправлений, на кото…

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v4FbsPostingShipPackageV4Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления. |
| products | array<v4FbsPostingShipPackageV4RequestProduct> |  | Список товаров в отправлении. |
| products[].exemplarsIds | array<string> |  | Идентификаторы экземпляров товара. |
| products[].product_id | integer (int64) | да | Идентификатор товара в системе продавца — SKU. |
| products[].quantity | integer (int32) | да | Количество экземпляров. |

## Ответы

### 200 — Результат сборки отправления

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | string |  | Номера отправлений, сформированные после сборки. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
