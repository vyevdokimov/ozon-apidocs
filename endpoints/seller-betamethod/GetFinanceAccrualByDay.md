---
spec: seller
path: /v1/finance/accrual/by-day
method: POST
operation_id: GetFinanceAccrualByDay
tags: [BetaMethod]
deprecated: false
---

# POST /v1/finance/accrual/by-day

**operationId:** `GetFinanceAccrualByDay`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить начисления за день**

Чтобы получить полный список начислений, используйте вместе с методом [/v1/finance/accrual/postings](#operation/GetFinanceAccrualPostings). Если укажете `last_id` в запросе, передайте значение `date` из предыдущего запроса, иначе вернётся ошибка `400 Bad Request`. Если вы запрашиваете информацию о начислениях за недавнюю дату, состав ответа может меняться из-за появления новых начислений. Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2008-Novye-beta-metody-dlia-polucheniia-nachislenii/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `finance.v1.GetFinanceAccrualByDayRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date | string | да | Дата начислений. Самая ранняя — 1 января 2022 года. Если укажете `last_id`, передайте значение `date` из предыдущего запроса. |
| last_id | string | да | Идентификатор последнего значения на странице. При первом запросе оставьте это поле пустым. Чтобы получить следующие значения, укажите `last_id` из ответа предыдущего запроса. Срок жизни идентификатора — 15 минут. |

## Ответы

### 200 — Начисления за день

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| accruals | array<finance.v1.GetFinanceAccrualByDayResponse.Accrual> |  | Список начислений по отправлению. |
| accruals[].accrued_category | object (finance.v1.GetFinanceAccrualByDayResponse.Accrual.AccruedCategory.Enum) |  |  |
| accruals[].container_fees.fees | array<finance.v1.GetFinanceAccrualByDayResponse.Accrual.ContainerFees.ContainerFee> |  | Начисления. |
| accruals[].date | string |  | Дата начислений. |
| accruals[].item_fees.fees | array<finance.v1.GetFinanceAccrualByDayResponse.Accrual.ItemFees.ItemFee> |  | Начисления по товару. |
| accruals[].non_item_fee.accrued | object (money.MoneyAccrued) |  |  |
| accruals[].non_item_fee.type_id | integer (int32) |  | Идентификатор типа начисления. Можно получить методом [/v1/finance/accrual/types](#operation/GetFinanceAccrualTypes). |
| accruals[].posting.delivery_schema | string |  | Схема продаж. |
| accruals[].posting.delivery_speed | integer (int32) |  | Скорость доставки. |
| accruals[].posting.products | array<finance.v1.GetFinanceAccrualByDayResponse.Accrual.Posting.Product> |  | Данные по товарам из отправления. |
| accruals[].total_amount.amount | string |  | Сумма. |
| accruals[].total_amount.currency | string |  | Валюта. |
| accruals[].accrual_id | integer (int64) |  | Идентификатор начисления. |
| accruals[].unit_number | string |  | Идентификатор заказа или услуги. Например, номер отправления или номер рекламного договора. |
| last_id | string |  | Идентификатор последнего значения на странице. Срок жизни идентификатора — 15 минут. Если параметр пустой, начислений больше нет. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
