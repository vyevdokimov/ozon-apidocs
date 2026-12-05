---
spec: seller
path: /v1/rating/index/fbs/info
method: POST
operation_id: RatingAPI_GetFBSRatingIndexInfoV1
tags: [SellerRating]
deprecated: false
---

# POST /v1/rating/index/fbs/info

**operationId:** `RatingAPI_GetFBSRatingIndexInfoV1`  
**Теги:** SellerRating  
**Статус:** актуален

**Получить индекс ошибок FBS и rFBS**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Индекс ошибок

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| currency_code | string |  | Код валюты стоимости обработки ошибок. |
| defects | array<GetFBSRatingIndexInfoV1ResponseIndexDynamics> |  | Индекс ошибок по дням. |
| defects[].date | string |  | Дата в формате `YYYY-MM-DD`. |
| defects[].index_by_date | number (double) |  | Значение индекса ошибок. |
| defects[].processing_costs_sum_by_date | number (double) |  | Расходы на обработку ошибок. |
| index | number (double) |  | Значение индекса ошибок за период. |
| period_from | string |  | Дата начала расчётного периода в формате `YYYY-MM-DD`. |
| period_to | string |  | Дата окончания расчётного периода в формате `YYYY-MM-DD`. |
| processing_costs_sum | number (double) |  | Расходы на обработку ошибок за период. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
