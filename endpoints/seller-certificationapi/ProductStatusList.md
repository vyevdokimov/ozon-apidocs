---
spec: seller
path: /v1/product/certificate/product_status/list
method: POST
operation_id: ProductStatusList
tags: [CertificationAPI]
deprecated: false
---

# POST /v1/product/certificate/product_status/list

**operationId:** `ProductStatusList`  
**Теги:** CertificationAPI  
**Статус:** актуален

**Список возможных статусов товаров**

Метод для получения списка возможных статусов товаров при их привязке к сертификату.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Список статусов товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<v1StatusCodeNamePair> |  | Список статусов товаров. |
| result[].code | string |  | Код статуса товара при привязке к сертификату. |
| result[].name | string |  | Описание статуса. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
