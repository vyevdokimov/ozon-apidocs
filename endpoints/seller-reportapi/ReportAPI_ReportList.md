---
spec: seller
path: /v1/report/list
method: POST
operation_id: ReportAPI_ReportList
tags: [ReportAPI]
deprecated: false
---

# POST /v1/report/list

**operationId:** `ReportAPI_ReportList`  
**Теги:** ReportAPI  
**Статус:** актуален

**Список отчётов**

Возвращает список отчётов, которые были сформированы раньше.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `reportReportListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| page | integer (int32) | да | Номер страницы. |
| page_size | integer (int32) | да | Количество значений на странице: - по умолчанию — 100, - маĸсимальное значение — 1000. |
| report_type | object (ReportListRequestReportType) |  |  |

## Ответы

### 200 — Список отчётов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.reports | array<reportReport> |  | Массив со всеми сгенерированными отчётами. |
| result.reports[].additional_data | array<report.common.Report.AdditionalDataItem> |  | Дополнительные параметры. |
| result.reports[].code | string |  | Уникальный идентификатор отчёта. Чтобы получить отчёт, передайте это значение в метод [/v1/report/info](#operation/ReportAPI_ReportInfo). |
| result.reports[].created_at | string (date-time) |  | Дата создания отчёта. |
| result.reports[].error | string |  | Код ошибки при генерации отчёта. |
| result.reports[].expires_at | string (date-time) |  | Дата и время, до которых отчёт доступен по ссылке. Поле вернётся пустым, если отчёт сформирован до 14 октября 2025. |
| result.reports[].file | string |  | Ссылка на XLSX-файл. Для отчёта с типом `SELLER_RETURNS` ссылка доступна 5 минут после выполнения запроса. |
| result.reports[].params | object |  | Массив с фильтрами, указанными при создании отчёта продавцом. |
| result.reports[].report_type | string |  | Тип отчёта: - `SELLER_PRODUCTS` — отчёт по товарам; - `SELLER_STOCK` — отчёт об остатках товаров; - `SELLER_RETURNS` — отчёт о возвратах; - `SELLER_POSTINGS` — отчёт об отправлениях; - `SELLER_DISCOUNTED` — отчёт об уценённых товарах; - `MUTUAL_SETTLEMENT` — отчёт о взаиморасчётах; - `DOCUMENT_B2B_SALES` — отчёт о продажах юридическим лицам; - `COMPENSATION_REPORT` — отчёт о компенсациях; - `DECOMPENSATION_REPORT` — отчёт о декомпенсациях; - `MARKED_PRODUCTS_SALES` — отчёт по продажам маркированных товаров; - `SELLER_PLACEMENT_BY_PRODUCTS` — отчёт о стоимости размещения по товарам; - `SELLER_… |
| result.reports[].status | string |  | Статус генерации отчёта: - `waiting` — в очереди на обработку, - `processing` — обрабатывается, - `success` — отчёт успешно создан, - `failed` — ошибка при создании отчёта. |
| result.total | integer (int32) |  | Суммарное количество отчётов. |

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
