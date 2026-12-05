---
spec: seller
path: /v1/brand/company-certification/list
method: POST
operation_id: BrandAPI_BrandCompanyCertificationList
tags: [BrandAPI]
deprecated: false
---

# POST /v1/brand/company-certification/list

**operationId:** `BrandAPI_BrandCompanyCertificationList`  
**Теги:** BrandAPI  
**Статус:** актуален

**Список сертифицируемых брендов**

Метод для получения списка брендов, для которых требуется предоставить сертификат. Ответ содержит список брендов, товары которых есть в вашем личном кабинете. Список брендов может изменяться, если Ozon получит требование от бренда предоставлять сертификат. [Подробнее о работе с брендами в Базе знаний продавца](https://seller-edu.ozon.ru/libra/work-with-goods/trebovaniya-k-kartochkam-tovarov/characteristics/brendy)

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `brandBrandCompanyCertificationListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| page | integer (int32) | да | Номер страницы, возвращаемой в запросе. |
| page_size | integer (int32) | да | Количество элементов на странице. |

## Ответы

### 200 — Список брендов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.brand_certification | array<BrandCompanyCertificationListResponseBrandCertification> |  | Информация о сертифицируемых брендах. |
| result.brand_certification[].brand_name | string |  | Название бренда. |
| result.brand_certification[].has_certificate | boolean |  | Признак, что требуется сертификат: - `true` — сертификат не нужен; - `false` — требуется сертификат. |
| result.total | integer (int64) |  | Общее количество брендов. |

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
