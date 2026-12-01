---
spec: seller
path: /v1/finance/balance
method: POST
operation_id: GetFinanceBalanceV1
tags: [BetaMethod]
deprecated: false
---

# POST /v1/finance/balance

**operationId:** `GetFinanceBalanceV1`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить отчёт о балансе**

Соответствует разделу **Финансы → Баланс** в личном кабинете. Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1732-Novyi-metod-polucheniia-dannykh-po-balansu/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1GetFinanceBalanceV1Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_from | string (date-time) | да | Дата начала отчётного периода в формате `YYYY-MM-DD`. |
| date_to | string (date-time) | да | Дата окончания отчётного периода в формате `YYYY-MM-DD`. Максимальный период между `date_from` и `date_to` — 30 дней. |

## Ответы

### 200 — Отчёт о балансе

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cashflows.returns.amount.currency_code | string |  | Валюта. |
| cashflows.returns.amount.value | number (double) |  | Сумма. |
| cashflows.returns.amount_details.partner_programs | object (v1GetFinanceBalanceV1ResponsePartnerMoney) |  |  |
| cashflows.returns.amount_details.points_for_discounts | string |  | Баллы за скидки. |
| cashflows.returns.amount_details.revenue | object (v1GetFinanceBalanceV1ResponseRevenueMoney) |  |  |
| cashflows.returns.fee.currency_code | string |  | Валюта. |
| cashflows.returns.fee.value | number (double) |  | Сумма. |
| cashflows.sales.amount.currency_code | string |  | Валюта. |
| cashflows.sales.amount.value | number (double) |  | Сумма. |
| cashflows.sales.amount_details.partner_programs | object (v1GetFinanceBalanceV1ResponsePartnerMoney) |  |  |
| cashflows.sales.amount_details.points_for_discounts | string |  | Баллы за скидки. |
| cashflows.sales.amount_details.revenue | object (v1GetFinanceBalanceV1ResponseRevenueMoney) |  |  |
| cashflows.sales.fee.currency_code | string |  | Валюта. |
| cashflows.sales.fee.value | number (double) |  | Сумма. |
| cashflows.services | array<GetFinanceBalanceV1ResponseService> |  | Начисления за другие услуги. |
| cashflows.services[].amount | object (v1GetFinanceBalanceV1ResponseServicesMoney) |  |  |
| cashflows.services[].name | string |  | Cистемное название услуги. |
| total.accrued.currency_code | string |  | Валюта. |
| total.accrued.value | number (double) |  | Сумма. |
| total.closing_balance.currency_code | string |  | Валюта. |
| total.closing_balance.value | number (double) |  | Сумма. |
| total.opening_balance.currency_code | string |  | Валюта. |
| total.opening_balance.value | number (double) |  | Сумма. |
| total.payments | array<v1GetFinanceBalanceV1ResponsePaymentsMoney> |  | Выплаты за период. |
| total.payments[].currency_code | string |  | Валюта. |
| total.payments[].value | number (double) |  | Сумма. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
