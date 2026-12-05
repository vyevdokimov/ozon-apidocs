---
spec: seller
path: /v2/product/certification/params
method: POST
operation_id: ProductCertificateParams
tags: [CertificationAPI]
deprecated: false
---

# POST /v2/product/certification/params

**operationId:** `ProductCertificateParams`  
**Теги:** CertificationAPI  
**Статус:** актуален

**Получить обязательные параметры для создания сертификата качества**

Используйте информацию о параметрах в запросе метода [/v2/product/certificate/create](#operation/ProductCertificateCreate).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `certification.v2.ProductCertificateParamsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| params.accordance_type | object (certification.v2.ProductCertificateParamsRequest.Params.AccordanceType.Enum) |  |  |
| params.certificate_country | string |  | Код страны, где выдали сертификат. Укажите код в верхнем регистре. |
| params.certificate_type | object (certification.v2.ProductCertificateParamsRequest.Params.CertificateType.Enum) |  |  |
| params.expired_date.date.day | integer (int32) |  | День. |
| params.expired_date.date.month | integer (int32) |  | Месяц. |
| params.expired_date.date.year | integer (int32) |  | Год. |
| params.expired_date.infinite | boolean |  | `true`, если сертификат бессрочный. Не передавайте параметр, если указали `date`. |
| params.files | array<certification.v2.ProductCertificateParamsRequest.Params.File> |  | Файлы сертификата. Общий размер файлов — не больше 10 МБ. |
| params.files[].file_content | string | да | Файл в кодировке Base64. |
| params.files[].name | string | да | Название файла с расширением `.jpg`, `.jpeg`, `.png` или `.pdf`. |
| params.issue_date | string (date-time) |  | Дата выдачи сертификата. |
| params.link_to_registry | string |  | Ссылка на государственный реестр. |
| params.name | string |  | Название сертификата. |
| params.number | string |  | Номер сертификата. |
| params.product_type | object (certification.v2.ProductCertificateParamsRequest.Params.ProductType.Enum) |  |  |
| params.skus | array<string> |  | Список идентификаторов товара в системе Ozon — SKU. |

## Ответы

### 200 — Обязательные параметры для создания сертификата

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| params | array<certification.v2.ProductCertificateParamsResponse.Param> |  | Параметры для создания сертификата. |
| params[].name | string |  | Название параметра сертификата: - `NAME` — название; - `CERTIFICATE_TYPE` — тип; - `NUMBER` — номер; - `FILES` — файл с сертификатом в кодировке Base64; - `CERTIFICATE_COUNTRY` — страна выдачи; - `ACCORDANCE_TYPE` — стандарт сертификации; - `SKUS` — список идентификаторов товара в системе Ozon, SKU; - `ISSUE_DATE` — дата выпуска; - `EXPIRED_DATE` — дата истечения; - `LINK_TO_REGISTRY` — ссылка на государственный реестр; - `PRODUCT_TYPE` — тип товаров; - `INFINITE` — бессрочность. |
| params[].required | boolean |  | `true`, если параметр обязательный. |
| params[].variants | array<certification.v2.ProductCertificateParamsResponse.Param.Variant> |  | Список возможных значений. |
| params[].variants | array<certification.v2.ProductCertificateParamsResponse.Param.Variant> |  | Список возможных значений. |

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
