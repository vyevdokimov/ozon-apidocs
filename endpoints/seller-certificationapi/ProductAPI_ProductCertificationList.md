---
spec: seller
path: /v2/product/certification/list
method: POST
operation_id: ProductAPI_ProductCertificationList
tags: [CertificationAPI]
deprecated: false
---

# POST /v2/product/certification/list

**operationId:** `ProductAPI_ProductCertificationList`  
**Теги:** CertificationAPI  
**Статус:** актуален

**Список сертифицируемых категорий**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2ProductCertificationListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| page | integer (int64) | да | Номер страницы. |
| page_size | integer (int64) | да | Количество элементов на странице. |

## Ответы

### 200 — Список сертифицируемых категорий

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| certification | array<ProductCertificationListResponseCertificationv2> |  | Информация о сертифицируемых категориях. |
| certification[].category_id | integer (int64) |  | Идентификатор сертифицируемой категории. |
| certification[].category_name | string |  | Название сертифицируемой категории. |
| certification[].is_required | boolean |  | Признак обязательной характеристики. |
| certification[].type_id | integer (int64) |  | Идентификатор типа сертифицируемой категории. |
| certification[].type_name | string |  | Название типа сертифицируемой категории. |
| total | integer (int64) |  | Всего категорий. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
