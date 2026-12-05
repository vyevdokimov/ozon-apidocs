---
spec: seller
path: /v1/product/certificate/info
method: POST
operation_id: CertificateInfo
tags: [CertificationAPI]
deprecated: false
---

# POST /v1/product/certificate/info

**operationId:** `CertificateInfo`  
**Теги:** CertificationAPI  
**Статус:** актуален

**Информация о сертификате**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ProductCertificateInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| certificate_number | string | да | Идентификатор сертификата. |

## Ответы

### 200 — Информация о сертификате

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.certificate_id | integer (int32) |  | Идентификатор. |
| result.certificate_number | string |  | Номер. |
| result.certificate_name | string |  | Название. |
| result.type_code | string |  | Тип. |
| result.status_code | string |  | Статус. |
| result.accordance_type_code | string |  | Тип соответствия требованиям. |
| result.rejection_reason_code | string |  | Причина отклонения сертификата. |
| result.verification_comment | string |  | Комментарий модератора. |
| result.issue_date | string (date-time) |  | Дата создания. |
| result.expire_date | string (date-time) |  | Дата окончания действия. |
| result.products_count | integer (int32) |  | Количество товаров, привязанных к сертификату. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
