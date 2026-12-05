---
spec: seller
path: /v4/posting/fbs/ship
method: POST
operation_id: PostingAPI_ShipFbsPostingV4
tags: [FBS&rFBSMarks]
deprecated: false
---

# POST /v4/posting/fbs/ship

**operationId:** `PostingAPI_ShipFbsPostingV4`  
**Теги:** FBS&rFBSMarks  
**Статус:** актуален

**Собрать заказ (версия 4)**

Ответ с кодом 200 не гарантирует успешную сборку заказа. Используйте метод /v3/posting/fbs/get , чтобы проверить, что заказ собран. Если в ответе указан result.substatus = ship_failed , повторите сборку заказа. Делит заказ на отправления и переводит его в статус `awaiting_deliver`. Каждый элемент в `packages` может содержать несколько элементов `products` или отправлений. Каждый элемент в `products` — это товар, включённый в данное отправление. Разделить заказ нужно, если: - товары не помещаются в одну упаковку, - товары нельзя сложить в одну упаковку. Чтобы разделить заказ, передайте в масси…

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `fbsv4FbsPostingShipV4Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| packages | array<FbsPostingShipV4RequestPackage> | да | Список упаковок. Каждая упаковка содержит список отправлений, на которые делится заказ. |
| posting_number | string | да | Номер отправления. |
| with.additional_data | boolean |  | Чтобы получить дополнительную информацию, передайте `true`. |

## Ответы

### 200 — Результат сборки заказа

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| additional_data | array<FbsPostingShipV4ResponseShipAdditionalData> |  | Дополнительная информация об отправлениях. |
| result | array<string> |  | Результат сборки отправлений. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
