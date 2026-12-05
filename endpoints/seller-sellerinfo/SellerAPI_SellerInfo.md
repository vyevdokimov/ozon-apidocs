---
spec: seller
path: /v1/seller/info
method: POST
operation_id: SellerAPI_SellerInfo
tags: [SellerInfo]
deprecated: false
---

# POST /v1/seller/info

**operationId:** `SellerAPI_SellerInfo`  
**Теги:** SellerInfo  
**Статус:** актуален

**Информация о кабинете продавца**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Информация о кабинете продавца

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| company.country | string |  | Страна. |
| company.currency | string |  | Валюта: - `RUB` — российский рубль; - `EUR` — евро; - `USD` — доллар США; - `CNY` — юань; - `BYN` — белорусский рубль; - `KZT` — тенге; - `KGS` — киргизский сом. |
| company.inn | string |  | ИНН. |
| company.legal_name | string |  | Название юридического лица. |
| company.name | string |  | Название компании на Ozon. |
| company.ogrn | string |  | ОГРН. |
| company.ownership_form | string |  | Форма собственности. |
| company.tax_system | object (CompanyTaxSystemEnum) |  |  |
| ratings | array<SellerInfoResponseRating> |  | Список рейтингов. |
| ratings[].current_value.date_from | string (date-time) |  | Дата начала подсчёта рейтинга. |
| ratings[].current_value.date_to | string (date-time) |  | Дата конца подсчёта рейтинга. |
| ratings[].current_value.formatted | string |  | Отформатированное значение рейтинга. |
| ratings[].current_value.status | object (v1RatingStatus) |  |  |
| ratings[].current_value.value | number (double) |  | Значение рейтинга в системе. |
| ratings[].name | string |  | Название рейтинга. |
| ratings[].past_value.date_from | string (date-time) |  | Дата начала подсчёта рейтинга. |
| ratings[].past_value.date_to | string (date-time) |  | Дата конца подсчёта рейтинга. |
| ratings[].past_value.formatted | string |  | Отформатированное значение рейтинга. |
| ratings[].past_value.status | object (v1RatingStatus) |  |  |
| ratings[].past_value.value | number (double) |  | Значение рейтинга в системе. |
| ratings[].rating | string |  | Название рейтинга в системе. |
| ratings[].status | object (RatingStatusEnum) |  |  |
| ratings[].value_type | object (SellerInfoResponseRatingTypeEnum) |  |  |
| subscription.is_premium | boolean |  | `true`, если есть подписка. |
| subscription.type | object (SellerInfoResponseSubscriptionTypeEnum) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
