---
spec: seller
path: /v1/finance/accrual/postings
method: POST
operation_id: GetFinanceAccrualPostings
tags: [BetaMethod]
deprecated: false
---

# POST /v1/finance/accrual/postings

**operationId:** `GetFinanceAccrualPostings`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить начисления по отправлениям**

Чтобы получить полный список начислений, используйте вместе с методом [/v1/finance/accrual/by-day](#operation/GetFinanceAccrualByDay). Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2008-Novye-beta-metody-dlia-polucheniia-nachislenii/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `finance.v1.GetFinanceAccrualPostingsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_numbers | array<string> | да | Номера отправлений. |

## Ответы

### 200 — Начисления по отправлениям

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_accruals | array<finance.v1.GetFinanceAccrualPostingsResponse.PostingAccruals> |  | Список начислений по отправлениям. |
| posting_accruals[].accruals | array<finance.v1.GetFinanceAccrualPostingsResponse.PostingAccruals.Accrual> |  | Список начислений. |
| posting_accruals[].accruals | array<finance.v1.GetFinanceAccrualPostingsResponse.PostingAccruals.Accrual> |  | Список начислений. |
| posting_accruals[].posting_number | string |  | Номер отправления. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
