---
spec: seller
path: /v1/product/certification/list
method: POST
operation_id: ProductAPI_V1ProductCertificationList
tags: [CertificationAPI]
deprecated: false
---

# POST /v1/product/certification/list

**operationId:** `ProductAPI_V1ProductCertificationList`  
**Теги:** CertificationAPI  
**Статус:** актуален

**Список сертифицируемых категорий**

14 апреля 2025 года метод будет отключён. Переключитесь на /v2/product/certification/list .

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `productProductCertificationListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| page | integer (int32) |  | Номер страницы, возвращаемой в запросе. |
| page_size | integer (int32) |  | Количество элементов на странице. |

## Ответы

### 200 — Список сертифицируемых категорий

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.certification | array<ProductCertificationListResponseCertification> |  | Информация о сертифицируемых категориях. |
| result.certification[].category_name | string |  | Название сертифицируемой категории. |
| result.certification[].is_required | boolean |  | Признак обязательной характеристики. |
| result.total | integer (int64) |  | Всего категорий. |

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
