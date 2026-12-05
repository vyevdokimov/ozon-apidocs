---
spec: seller
path: /v1/product/certificate/rejection_reasons/list
method: POST
operation_id: RejectionReasonsList
tags: [CertificationAPI]
deprecated: false
---

# POST /v1/product/certificate/rejection_reasons/list

**operationId:** `RejectionReasonsList`  
**Теги:** CertificationAPI  
**Статус:** актуален

**Возможные причины отклонения сертификата**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Причины отклонения сертификата

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<v1StatusCodeNamePairRejection> |  | Причины отклонения сертификата. |
| result[].code | string |  | Код причины отклонения сертификата. |
| result[].name | string |  | Описание причины отклонения сертификата. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
