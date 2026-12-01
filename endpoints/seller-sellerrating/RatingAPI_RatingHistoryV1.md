---
spec: seller
path: /v1/rating/history
method: POST
operation_id: RatingAPI_RatingHistoryV1
tags: [SellerRating]
deprecated: false
---

# POST /v1/rating/history

**operationId:** `RatingAPI_RatingHistoryV1`  
**Теги:** SellerRating  
**Статус:** актуален

**Получить информацию о рейтингах продавца за период**

Информация о рейтингах за заданный период и с фильтром по нужному рейтингу. Соответствует разделу **Рейтинги → Рейтинги продавца** в личном кабинете.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1RatingHistoryV1Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_from | string (date-time) | да | Начало периода. |
| date_to | string (date-time) | да | Конец периода. |
| ratings | array<string> | да | Фильтр по рейтингу. Рейтинги, по которым нужно получить значение за период: - `rating_on_time` — процент заказов, выполненных вовремя за последние 30 дней. - `rating_review_avg_score_total` — средняя оценка всех товаров. - `rating_ssl` — оценка работы по FBO. Учитывает `rating_on_time_supply_delivery`, `rating_on_time_supply_cancellation` и `rating_order_accuracy`. - `rating_on_time_supply_delivery` — процент поставок, которые вы привезли на склад в выбранный временной интервал за последние 60 дней. - `rating_order_accuracy` — процент поставок без излишков, недостач, пересорта и брака за посл… |
| with_premium_scores | boolean |  | Признак, что в ответе нужно вернуть информацию о штрафных баллах в Premium-программе. |

## Ответы

### 200 — Информация о рейтингах

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| premium_scores | array<v1PremiumScores> |  | Информация о штрафных баллах в Premium-программе. |
| ratings | array<v1Rating> |  | Информация о рейтингах продавца. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
