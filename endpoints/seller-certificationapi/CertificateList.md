---
spec: seller
path: /v1/product/certificate/list
method: POST
operation_id: CertificateList
tags: [CertificationAPI]
deprecated: false
---

# POST /v1/product/certificate/list

**operationId:** `CertificateList`  
**Теги:** CertificationAPI  
**Статус:** актуален

**Список сертификатов**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ProductCertificateListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| offer_id | string |  | Идентификатор товара в системе продавца — артикул, привязанный к сертификату. Передайте параметр, если нужны сертификаты, к которым привязаны определённые товары. |
| status | string |  | Статус сертификата. Передайте параметр, если нужны сертификаты с определённым статусом. |
| type | string |  | Тип сертификата. Передайте параметр, если нужны сертификаты с определённым типом. |
| page | integer (int32) | да | Страница, с которой следует выводить список. Минимальное значение — 1. |
| page_size | integer (int32) | да | Количество объектов на странице. Значение — от 1 до 1000. |

## Ответы

### 200 — Список сертификатов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.certificates | array<v1Certificate> |  | Информация о сертификате. |
| result.certificates[].certificate_id | integer (int32) |  | Идентификатор. |
| result.certificates[].certificate_number | string |  | Номер. |
| result.certificates[].certificate_name | string |  | Название. |
| result.certificates[].type_code | string |  | Тип. |
| result.certificates[].status_code | string |  | Статус. |
| result.certificates[].accordance_type_code | string |  | Тип соответствия требованиям. |
| result.certificates[].rejection_reason_code | string |  | Причина отклонения сертификата. |
| result.certificates[].verification_comment | string |  | Комментарий модератора. |
| result.certificates[].issue_date | string (date-time) |  | Дата создания. |
| result.certificates[].expire_date | string (date-time) |  | Дата окончания действия. |
| result.certificates[].products_count | integer (int32) |  | Количество товаров, привязанных к сертификату. |
| result.page_count | integer (int32) |  | Количество страниц. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
