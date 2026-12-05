---
spec: seller
path: /v1/product/certificate/create
method: POST
operation_id: ProductAPI_ProductCertificateCreate
tags: [CertificationAPI]
deprecated: true
---

# POST /v1/product/certificate/create

**operationId:** `ProductAPI_ProductCertificateCreate`  
**Теги:** CertificationAPI  
**Статус:** устарел (deprecated)

**Добавить сертификаты для товаров**

31 августа 2026 года отключим метод. Переключитесь на методы /v2/product/certification/options , /v2/product/certification/params и /v2/product/certificate/create .

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема:

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| files | array<file> | да | Массив сертификатов для товара. Допустимые расширения jpg, jpeg, png, pdf. |
| name | string | да | Название сертификата. Максимум 100 символов. |
| number | string | да | Номер сертификата. Максимум 100 символов. |
| type_code | string | да | Тип сертификата. Чтобы получить доступные типы, используйте метод [GET /v1/product/certificate/types](#operation/ProductAPI_ProductCertificateTypes). |
| accordance_type_code | string |  | Тип соответствия требованиям. Чтобы получить доступные типы, используйте метод [GET /v1/product/certificate/accordance-types](#operation/ProductAPI_ProductCertificateAccordanceTypes). Параметр обязательный, если `type_code = declaration`, `certificate_of_conformity` или `safety_data_sheet`. |
| issue_date | string (date-time) | да | Дата начала действия сертификата. |
| expire_date | string (date-time) |  | Дата окончания действия сертификата. Может быть пустым для бессрочных сертификатов. Формат: `2021-04-30T11:31:26Z`. |

## Ответы

### 200 — Идентификатор загруженного сертификата

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| — | integer |  |  |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
