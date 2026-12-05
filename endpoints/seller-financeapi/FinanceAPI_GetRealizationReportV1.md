---
spec: seller
path: /v1/finance/realization/posting
method: POST
operation_id: FinanceAPI_GetRealizationReportV1
tags: [FinanceAPI]
deprecated: true
---

# POST /v1/finance/realization/posting

**operationId:** `FinanceAPI_GetRealizationReportV1`  
**Теги:** FinanceAPI  
**Статус:** устарел (deprecated)

**Позаказный отчёт о реализации товаров**

17 января 2027 года отключим метод. Переключитесь на /v1/report/finance/realization/list , /v1/report/finance/realization/number/posting/create и /v1/report/info . Метод недоступен для продавцов, которые заключили договор с ТОО «ОЗОН Маркетплейс Казахстан». Отчёт о реализации доставленных и возвращённых товаров с детализацией по каждому заказу. Отмены и невыкупы не включаются. Отчёт доступен с настоящего времени по август 2023 года включительно.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetRealizationReportPostingRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| month | integer (int32) | да | Месяц. |
| year | integer (int32) | да | Год. |

## Ответы

### 200 — Позаказный отчёт о реализации

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| header.contract_date | string |  | Дата заключения договора. |
| header.contract_number | string |  | Номер договора. |
| header.currency_sys_name | string |  | Валюта. |
| header.doc_date | string |  | Дата формирования документа. |
| header.number | string |  | Номер отчёта о реализации. |
| header.payer_inn | string |  | ИНН плательщика. |
| header.payer_kpp | string |  | КПП плательщика. |
| header.payer_name | string |  | Название плательщика. |
| header.receiver_inn | string |  | ИНН получателя. |
| header.receiver_kpp | string |  | КПП получателя. |
| header.receiver_name | string |  | Название получателя. |
| header.start_date | string |  | Начало периода. |
| header.stop_date | string |  | Конец периода. |
| rows | array<v1GetRealizationReportPostingResponseRow> |  | Таблица отчёта. |
| rows[].commission_ratio | number (double) |  | Доля комиссии за продажу по категории. |
| rows[].delivery_commission.amount | number (double) |  | Сумма. |
| rows[].delivery_commission.bonus | number (double) |  | Баллы за скидки. |
| rows[].delivery_commission.commission | number (double) |  | Итоговая комиссия с учётом скидок и наценки. Для отчётов до 30 апреля 2024 года. |
| rows[].delivery_commission.compensation | number (double) |  | Доплата за счёт Ozon. Для отчётов до 30 апреля 2024 года. |
| rows[].delivery_commission.price_per_instance | number (double) |  | Цена за экземпляр. |
| rows[].delivery_commission.quantity | integer (int32) |  | Количество товара. |
| rows[].delivery_commission.standard_fee | number (double) |  | Базовое вознаграждение Ozon. |
| rows[].delivery_commission.bank_coinvestment | number (double) |  | Выплаты по механикам лояльности партнёров: зелёные цены. |
| rows[].delivery_commission.stars | number (double) |  | Выплаты по механикам лояльности партнёров: звёзды. |
| rows[].delivery_commission.pick_up_point_coinvestment | number (double) |  | Выплаты по механикам лояльности партнёров: АПВЗ. |
| rows[].delivery_commission.total | number (double) |  | Итого к начислению. |
| rows[].item.barcode | string |  | Штрихкод товара. |
| rows[].item.name | string |  | Наименование товара. |
| rows[].item.offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| rows[].item.sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| rows[].return_commission.amount | number (double) |  | Сумма. |
| rows[].return_commission.bonus | number (double) |  | Баллы за скидки. |
| rows[].return_commission.commission | number (double) |  | Итоговая комиссия с учётом скидок и наценки. Для отчётов до 30 апреля 2024 года. |
| rows[].return_commission.compensation | number (double) |  | Доплата за счёт Ozon. Для отчётов до 30 апреля 2024 года. |
| rows[].return_commission.price_per_instance | number (double) |  | Цена за экземпляр. |
| rows[].return_commission.quantity | integer (int32) |  | Количество товара. |
| rows[].return_commission.standard_fee | number (double) |  | Базовое вознаграждение Ozon. |
| rows[].return_commission.bank_coinvestment | number (double) |  | Выплаты по механикам лояльности партнёров: зелёные цены. |
| rows[].return_commission.stars | number (double) |  | Выплаты по механикам лояльности партнёров: звёзды. |
| rows[].return_commission.pick_up_point_coinvestment | number (double) |  | Выплаты по механикам лояльности партнёров: АПВЗ. |
| rows[].return_commission.total | number (double) |  | Итого к начислению. |
| rows[].row_number | integer (int32) |  | Номер строки в отчёте. |
| rows[].seller_price_per_instance | number (double) |  | Цена продавца с учётом скидки. |
| rows[].order.posting_number | string |  | Номер отправления. |
| rows[].order.created_date | string |  | Дата заказа в формате «ГГГГ-ММ-ДД». |
| rows[].legal_entity_document.number | string |  | Номер счёта-фактуры. |
| rows[].legal_entity_document.sale_date | string |  | Дата в формате «ГГГГ-ММ-ДД». |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки: - `The requested report is too large. Use /v1/report/realization/posting/create.` — отчёт нельзя получить методом [/v1/finance/realization/posting](#operation/FinanceAPI_GetRealizationReportV1). Используйте метод [/v1/report/realization/posting/create](#operation/CreateCompanyFinanceRealizationPostingReport). - `Request validation error: invalid GetRealizationReportPostingRequest.Month: value must be inside range [1, 12]` — некорректное значение месяца. - `Year, Month, and Day parameters describe an un-representable DateTime.` — некорректная дата. - `Request validation error:… |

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
