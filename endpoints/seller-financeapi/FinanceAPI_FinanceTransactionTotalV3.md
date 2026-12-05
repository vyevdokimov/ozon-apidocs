---
spec: seller
path: /v3/finance/transaction/totals
method: POST
operation_id: FinanceAPI_FinanceTransactionTotalV3
tags: [FinanceAPI]
deprecated: false
---

# POST /v3/finance/transaction/totals

**operationId:** `FinanceAPI_FinanceTransactionTotalV3`  
**Теги:** FinanceAPI  
**Статус:** актуален

**Суммы транзакций**

Метод устаревает и будет отключён 8 сентября 2026 года. Переключитесь на /v1/finance/accrual/postings , /v1/finance/accrual/types , /v1/finance/accrual/by-day . Данные могут не соответствовать информации в личном кабинете. Возвращает итоговые суммы по транзакциям за указанный период. Если вы неправильно заполните номера отправлений, в ответе вернутся нулевые значения.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `financev3FinanceTransactionTotalsV3Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date.from | string (date-time) |  | Начало периода. Формат: `YYYY-MM-DDTHH:mm:ss.sssZ`. Пример: `2019-11-25T10:43:06.51`. |
| date.to | string (date-time) |  | Конец периода. Формат: `YYYY-MM-DDTHH:mm:ss.sssZ`. Пример: `2019-11-25T10:43:06.51`. |
| posting_number | string |  | Номер отправления. |
| transaction_type | string |  | Тип операции: - `all` — все, - `orders` — заказы, - `returns` — возвраты и отмены, - `services` — сервисные сборы, - `compensation` — компенсация, - `transferDelivery` — стоимость доставки, - `other` — прочее. |

## Ответы

### 200 — Суммы транзакций

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.accruals_for_sale | number (double) |  | Общая стоимость товаров и возвратов в заданный период. |
| result.compensation_amount | number (double) |  | Компенсации. |
| result.money_transfer | number (double) |  | Начисления за доставку и возвраты при работе по схеме «Доставка по выбору продавца». |
| result.others_amount | number (double) |  | Прочие начисления. |
| result.processing_and_delivery | number (double) |  | Стоимость услуг обработки отправлений, сборки заказов, магистрали и последней мили, а также доставки до введения новых комиссий и тарифов с 1 февраля 2021 года. Магистраль — доставка товаров между кластерами. Последняя миля — доставка товаров покупателю в пункт выдачи заказов, постамат или курьером. |
| result.refunds_and_cancellations | number (double) |  | Стоимость обратной магистрали, обработки возвратов, отмен и невыкупа товара, а также возвратов до введения новых комиссий и тарифов с 1 февраля 2021 года. Магистраль — доставка товаров между кластерами. Последняя миля — доставка товаров покупателю в пункт выдачи заказов, постамат или курьером. |
| result.sale_commission | number (double) |  | Сумма комиссии, которая была удержана при продаже товара и возвращена при его возврате. |
| result.services_amount | number (double) |  | Стоимость дополнительных услуг, не связанных напрямую с доставками и возвратами товаров. Например, продвижения или размещения товаров. |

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
