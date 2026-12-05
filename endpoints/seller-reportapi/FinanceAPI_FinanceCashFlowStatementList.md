---
spec: seller
path: /v1/finance/cash-flow-statement/list
method: POST
operation_id: FinanceAPI_FinanceCashFlowStatementList
tags: [ReportAPI]
deprecated: true
---

# POST /v1/finance/cash-flow-statement/list

**operationId:** `FinanceAPI_FinanceCashFlowStatementList`  
**Теги:** ReportAPI  
**Статус:** устарел (deprecated)

**Финансовый отчёт**

3 февраля 2027 года метод будет отключён. Переключитесь на /v1/finance/balance . Метод для получения финансового отчёта за периоды с 01 по 15 и с 16 по 31. Запросить отчёт за отдельные дни не получится. Соответствует разделу **Финансы → Баланс → Доходы и расходы** в личном кабинете.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v3FinanceCashFlowStatementListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date.from | string (date-time) | да | Дата, с ĸоторой рассчитывается отчёт. |
| date.to | string (date-time) | да | Дата, по ĸоторую рассчитывается отчёт. |
| page | integer (int32) | да | Номер страницы, возвращаемой в запросе. |
| with_details | boolean |  | `true`, если нужно добавить дополнительные параметры в ответ. |
| page_size | integer (int32) | да | Количество элементов на странице. |

## Ответы

### 200 — Финансовый отчёт

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.cash_flows | array<FinanceCashFlowStatementListResponseCashFlow> |  | Список отчётов. |
| result.details | array<object> |  | Детализированная информация. |
| result.details.begin_balance_amount | number (double) |  | Баланс на начало периода. |
| result.details.delivery | object (DetailsDeliveryDetails) |  | Результат работы метода. |
| result.details.delivery.total | number (double) |  | Общая сумма. |
| result.details.delivery.amount | number (double) |  | Сумма, на которую выкуплено товаров с учётом комиссий. |
| result.details.delivery.delivery_services | object (DetailsServices) |  | Плата за обработку и доставку. |
| result.details.invoice_transfer | number (double) |  | Сумма к выплате за период. |
| result.details.loan | number (double) |  | Перевод по договорам займа. |
| result.details.payments | array<object> |  | Выплачено в периоде. |
| result.details.payments.currency_code | string |  | Валюта. |
| result.details.payments.payment | number (double) |  | Сумма выплаты. |
| result.details.period | object (v3FinanceCashFlowStatementListResponsePeriod) |  | Период. |
| result.details.period.begin | string (date-time) |  | Начало периода. |
| result.details.period.end | string (date-time) |  | Конец периода. |
| result.details.period.id | integer (int64) |  | Идентификатор. |
| result.details.return.total | number (double) |  | Общая сумма. |
| result.details.return.amount | number (double) |  | Сумма, на которую получено возвратов с учётом комиссий. |
| result.details.return.return_services | object (DetailsReturns) |  | Плата за возвраты и отмены. |
| result.details.rfbs | object (DetailsRfbsDetails) |  | Перечисления по схеме rFBS. |
| result.details.rfbs.total | number (double) |  | Общая сумма. |
| result.details.rfbs.transfer_delivery | number (double) |  | Перечисления от покупателей. |
| result.details.rfbs.transfer_delivery_return | number (double) |  | Возврат перечислений покупателям. |
| result.details.rfbs.compensation_delivery_return | number (double) |  | Компенсация перечислений за доставку. |
| result.details.rfbs.partial_compensation | number (double) |  | Перечисления частичных компенсаций покупателям. |
| result.details.rfbs.partial_compensation_return | number (double) |  | Возврат частичных компенсаций. |
| result.details.services | object (DetailsService) |  | Услуги. |
| result.details.services.total | number (double) |  | Общая сумма. |
| result.details.services.items | array<FinanceCashFlowStatementListResponseService> |  | Детализация. |
| result.details.others | object (DetailsOthers) |  | Компенсация и прочие начисления. |
| result.details.others.total | number (double) |  | Общая сумма. |
| result.details.others.items | array<FinanceCashFlowStatementListResponseDetailsOthers> |  | Детализация. |
| result.details.end_balance_amount | number (double) |  | Баланс на конец периода. |
| result.page_count | integer (int64) |  | Количество страниц с отчётами. |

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
