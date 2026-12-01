---
spec: seller
path: /v1/product/certificate/delete
method: POST
operation_id: CertificateDelete
tags: [CertificationAPI]
deprecated: false
---

# POST /v1/product/certificate/delete

**operationId:** `CertificateDelete`  
**Теги:** CertificationAPI  
**Статус:** актуален

**Удалить сертификат**

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1ProductCertificateDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| certificate_id | integer (int32) | да | Идентификатор сертификата. |

## Ответы

### 200 — Результат удаления сертификата

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.is_delete | boolean |  | Удалён ли сертификат: - `true` — удалён, - `false` — не удалён. |
| result.error_message | string |  | Описание ошибок при удалении сертификата. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
