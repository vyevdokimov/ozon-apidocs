---
spec: seller
path: /v1/rating/summary
method: POST
operation_id: RatingAPI_RatingSummaryV1
tags: [SellerRating]
deprecated: false
---

# POST /v1/rating/summary

**operationId:** `RatingAPI_RatingSummaryV1`  
**Теги:** SellerRating  
**Статус:** актуален

**Получить информацию о текущих рейтингах продавца**

Рейтинг продавца по следующим показателям: индекс цен, доставки вовремя, процент отмен, жалобы и другие. Соответствует разделу **Рейтинги → Рейтинги продавца** в личном кабинете.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1Empty`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| — | object |  |  |

## Ответы

### 200 — Информация о рейтингах

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| groups | array<RatingSummaryV1ResponseGroup> |  | Список с группами рейтингов. |
| localization_index | array<RatingSummaryV1ResponseLocalIndex> |  | Данные по индексу локализации. Если за последние 14 дней у вас не было продаж, поля параметра будут пустыми. |
| penalty_score_exceeded | boolean |  | Признак, что баланс штрафных баллов превышен. |
| premium | boolean |  | Признак наличия подписки [Premium](https://seller-edu.ozon.ru/seller-rating/about-rating/premium-program). |
| premium_plus | boolean |  | Признак наличия подписки [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus). |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
