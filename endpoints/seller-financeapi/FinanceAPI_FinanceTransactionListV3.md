---
spec: seller
path: /v3/finance/transaction/list
method: POST
operation_id: FinanceAPI_FinanceTransactionListV3
tags: [FinanceAPI]
deprecated: false
---

# POST /v3/finance/transaction/list

**operationId:** `FinanceAPI_FinanceTransactionListV3`  
**Теги:** FinanceAPI  
**Статус:** актуален

**Список транзакций**

Метод устаревает и будет отключён 8 сентября 2026 года. Переключитесь на /v1/finance/accrual/postings , /v1/finance/accrual/types , /v1/finance/accrual/by-day . Используйте метод с последовательной отправкой запросов. Данные могут не соответствовать информации в личном кабинете. Возвращает подробную информацию по всем начислениям. Максимальный период, за который можно получить информацию в одном запросе — 1 месяц. Если в запросе не указывать `posting_number`, то в ответе будут все отправления за указанный период или отправления определённого типа.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `financev3FinanceTransactionListV3Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.date.from | string (date-time) |  | Начало периода. Формат: `YYYY-MM-DDTHH:mm:ss.sssZ`. Пример: `2019-11-25T10:43:06.51`. |
| filter.date.to | string (date-time) |  | Конец периода. Формат: `YYYY-MM-DDTHH:mm:ss.sssZ`. Пример: `2019-11-25T10:43:06.51`. |
| filter.operation_type | array<string> |  | Тип операции: - `ClientReturnAgentOperation` — получение возврата, отмены, невыкупа от покупателя; - `MarketplaceMarketingActionCostOperation` — услуги продвижения товаров; - `MarketplaceSaleReviewsOperation` — приобретение отзывов на платформе; - `MarketplaceSellerCompensationOperation` — прочие компенсации; - `OperationAgentDeliveredToCustomer` — доставка покупателю; - `OperationAgentDeliveredToCustomerCanceled` — доставка покупателю — исправленное начисление; - `OperationAgentStornoDeliveredToCustomer` — доставка покупателю — отмена начисления; - `OperationClaim` — начисление по претензии;… |
| filter.posting_number | string |  | Номер отправления. |
| filter.transaction_type | string |  | Тип начисления: - `all` — все, - `orders` — заказы, - `returns` — возвраты и отмены, - `services` — сервисные сборы, - `compensation` — компенсация, - `transferDelivery` — стоимость доставки, - `other` — прочее. Некоторые операции могут быть разделены во времени. Например, при приёме возврата от покупателя списывается стоимость товара и возвращается комиссия, а когда товар возвращается на склад, взимается стоимость услуги по обработке возврата. |
| page | integer (int64) | да | Номер страницы, возвращаемой в запросе. |
| page_size | integer (int64) | да | Количество элементов на странице. |

## Ответы

### 200 — Список транзакций

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.operations | array<FinanceTransactionListV3ResponseOperation> |  | Информация об операциях. |
| result.operations[].accruals_for_sale | number (double) |  | Стоимость товаров с учётом скидок продавца. |
| result.operations[].amount | number (double) |  | Итоговая сумма операции. |
| result.operations[].delivery_charge | number (double) |  | Стоимость доставки для начислений по тарифам, которые действовали до 1 февраля 2021 года, а также начислений для крупногабаритных товаров. |
| result.operations[].items | array<OperationItem> |  | Информация о товаре. |
| result.operations[].operation_date | string |  | Дата операции. |
| result.operations[].operation_id | integer (int64) |  | Идентификатор операции. |
| result.operations[].operation_type | string |  | Тип операции. |
| result.operations[].operation_type_name | string |  | Название типа операции. |
| result.operations[].posting | object (OperationPosting) |  |  |
| result.operations[].return_delivery_charge | number (double) |  | Плата за возвраты и отмены для начислений по тарифам, которые действовали до 1 февраля 2021 года, а также начислений для крупногабаритных товаров. |
| result.operations[].sale_commission | number (double) |  | Комиссия за продажу или возврат комиссии за продажу. |
| result.operations[].services | array<OperationService> |  | Название услуги. |
| result.operations[].type | string |  | Тип начисления: - `all` — все, - `orders` — заказы, - `returns` — возвраты и отмены, - `services` — сервисные сборы, - `compensation` — компенсация, - `transferDelivery` — стоимость доставки, - `other` — прочее. |
| result.page_count | integer (int64) |  | Количество страниц. Если 0, страниц больше нет. |
| result.row_count | integer (int64) |  | Количество транзакций на всех страницах. Если 0, транзакций больше нет. |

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
