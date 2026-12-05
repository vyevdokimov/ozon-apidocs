---
spec: seller
path: /v2/product/certificate/accordance-types/list
method: GET
operation_id: CertificateAccordanceTypes
tags: [CertificationAPI]
deprecated: false
---

# GET /v2/product/certificate/accordance-types/list

**operationId:** `CertificateAccordanceTypes`  
**Теги:** CertificationAPI  
**Статус:** актуален

**Список типов соответствия требованиям (версия 2)**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Список типов соответствия требованиям

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.base | array<v2ProductCertificateAccordanceTypesResponseType> |  | Основные типы соответствия требованиям. |
| result.base[].code | string |  | Код типа соответствия требованиям. |
| result.base[].title | string |  | Описание типа соответствия требованиям. |
| result.hazard | array<v2ProductCertificateAccordanceTypesResponseType> |  | Типов соответствия требованиям, относящиеся к опасным товарам. |
| result.hazard[].code | string |  | Код типа соответствия требованиям. |
| result.hazard[].title | string |  | Описание типа соответствия требованиям. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
