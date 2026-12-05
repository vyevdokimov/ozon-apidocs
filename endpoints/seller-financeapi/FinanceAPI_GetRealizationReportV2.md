---
spec: seller
path: /v2/finance/realization
method: POST
operation_id: FinanceAPI_GetRealizationReportV2
tags: [FinanceAPI]
deprecated: true
---

# POST /v2/finance/realization

**operationId:** `FinanceAPI_GetRealizationReportV2`  
**Теги:** FinanceAPI  
**Статус:** устарел (deprecated)

**Отчёт о реализации товаров (версия 2)**

17 января 2027 года отключим метод. Переключитесь на /v1/report/finance/realization/list , /v1/report/finance/realization/number/create и /v1/report/info . Метод недоступен для продавцов, которые заключили договор с ТОО «ОЗОН Маркетплейс Казахстан». Метод позволяет получить отчёт за период не раньше августа 2023 года. Отчёты за более ранние периоды доступны в личном кабинете. Отчёт о реализации доставленных и возвращённых товаров за месяц. Отмены и невыкупы не включаются. Соответствует разделу **Финансы → Документы → Отчёты о реализации → Отчёт о реализации товара** в личном кабинете. Отчёт п…

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2GetRealizationReportRequestV2`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| month | integer (int32) | да | Месяц. |
| year | integer (int32) | да | Год. |

## Ответы

### 200 — Отчёт о реализации

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.header.contract_date | string |  | Дата заключения договора. |
| result.header.contract_number | string |  | Номер договора. |
| result.header.currency_sys_name | string |  | Валюта. |
| result.header.doc_date | string |  | Дата формирования документа. |
| result.header.number | string |  | Номер отчёта о реализации. |
| result.header.payer_inn | string |  | ИНН плательщика. |
| result.header.payer_kpp | string |  | КПП плательщика. |
| result.header.payer_name | string |  | Название плательщика. |
| result.header.receiver_inn | string |  | ИНН получателя. |
| result.header.receiver_kpp | string |  | КПП получателя. |
| result.header.receiver_name | string |  | Название получателя. |
| result.header.start_date | string |  | Начало периода. |
| result.header.stop_date | string |  | Конец периода. |
| result.rows | array<GetRealizationReportResponseV2Row> |  | Таблица отчёта. |
| result.rows[].commission_ratio | number (double) |  | Доля комиссии за продажу по категории. |
| result.rows[].delivery_commission | object (RowItemCommission) |  |  |
| result.rows[].item | object (RowItem) |  |  |
| result.rows[].return_commission | object (RowItemCommissionReturn) |  |  |
| result.rows[].rowNumber | integer (int32) |  | Номер строки в отчёте. |
| result.rows[].seller_price_per_instance | number (double) |  | Цена продавца с учётом скидки. |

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
