---
spec: seller
path: /v1/rating/index/fbs/posting/list
method: POST
operation_id: RatingAPI_ListFBSRatingIndexPostingsV1
tags: [SellerRating]
deprecated: false
---

# POST /v1/rating/index/fbs/posting/list

**operationId:** `RatingAPI_ListFBSRatingIndexPostingsV1`  
**Теги:** SellerRating  
**Статус:** актуален

**Список отправлений, которые повлияли на индекс ошибок FBS и rFBS**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1ListFBSRatingIndexPostingsV1Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.date_from | string (date-time) | да | Дата начала периода. |
| filter.date_to | string (date-time) | да | Дата конца периода. |
| filter.posting_numbers | array<string> |  | Номера отправлений. |
| limit | integer (int64) | да | Количество значений в ответе. |

## Ответы

### 200 — Список отправлений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| errors | array<ListFBSRatingIndexPostingsV1ResponseError> |  | Отправления, которые повлияли на индекс. |
| errors[].charge_percent | number (double) |  | Процент стоимости обработки от стоимости отправления. |
| errors[].charge_price | number (double) |  | Стоимость обработки ошибок. |
| errors[].charge_price_currency_code | string |  | Код валюты стоимости обработки ошибок: - `RUB` — российский рубль, - `BYN` — белорусский рубль, - `KZT` — тенге, - `EUR` — евро, - `USD` — доллар США, - `CNY` — юань. |
| errors[].delivery_schema | string |  | Схема доставки: - `FBS`, - `rFBS`, - `erFBS`. |
| errors[].error_at | string (date-time) |  | Дата, когда возникла ошибка. |
| errors[].has_grace_status | boolean |  | `true`, если у отправления льготный статус. |
| errors[].index | number (double) |  | Значение индекса ошибок. |
| errors[].posting_error_type | object (PostingErrorTypeEnum) |  |  |
| errors[].posting_number | string |  | Номер отправления. |
| errors[].product_price | number (double) |  | Стоимость товара в отправлении. |
| errors[].product_price_currency_code | string |  | Код валюты стоимости товара: - `RUB` — российский рубль, - `BYN` — белорусский рубль, - `KZT` — тенге, - `EUR` — евро, - `USD` — доллар США, - `CNY` — юань. |
| has_next | boolean |  | `true`, если в ответе вернулись не все отправления. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
