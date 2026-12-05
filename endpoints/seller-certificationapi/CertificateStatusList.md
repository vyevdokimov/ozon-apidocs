---
spec: seller
path: /v1/product/certificate/status/list
method: POST
operation_id: CertificateStatusList
tags: [CertificationAPI]
deprecated: false
---

# POST /v1/product/certificate/status/list

**operationId:** `CertificateStatusList`  
**Теги:** CertificationAPI  
**Статус:** актуален

**Возможные статусы сертификатов**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Возможные статусы сертификатов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<v1StatusCodeNamePairStatuses> |  | Список возможных статусов сертификатов. |
| result[].code | string |  | Код статуса сертификата. |
| result[].name | string |  | Описание статуса. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
