---
spec: seller
path: /v1/report/info
method: POST
operation_id: ReportAPI_ReportInfo
tags: [ReportAPI]
deprecated: false
---

# POST /v1/report/info

**operationId:** `ReportAPI_ReportInfo`  
**Теги:** ReportAPI  
**Статус:** актуален

**Информация об отчёте**

Возвращает информацию о созданном ранее отчёте по его идентификатору.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `reportReportInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | string | да | Уникальный идентификатор отчёта. |

## Ответы

### 200 — Информация об отчёте

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.additional_data | array<report.common.Report.AdditionalDataItem> |  | Дополнительные параметры. |
| result.additional_data[].key | string |  | Ключ дополнительного параметра. |
| result.additional_data[].value | string |  | Значение дополнительного параметра. |
| result.code | string |  | Уникальный идентификатор отчёта. |
| result.created_at | string (date-time) |  | Дата создания отчёта. |
| result.error | string |  | Код ошибки при генерации отчёта. |
| result.expires_at | string (date-time) |  | Дата и время, до которых отчёт доступен по ссылке. Поле вернётся пустым, если отчёт сформирован до 14 октября 2025. |
| result.file | string |  | Ссылка на XLSX-файл. Для отчёта с типом `SELLER_RETURNS` ссылка доступна 5 минут после выполнения запроса. |
| result.params | object |  | Массив с фильтрами, указанными при создании отчёта продавцом. |
| result.report_type | string |  | Тип отчёта: - `SELLER_PRODUCTS` — отчёт по товарам; - `SELLER_STOCK` — отчёт об остатках товаров; - `SELLER_RETURNS` — отчёт о возвратах; - `SELLER_POSTINGS` — отчёт об отправлениях; - `SELLER_DISCOUNTED` — отчёт об уценённых товарах; - `MUTUAL_SETTLEMENT` — отчёт о взаиморасчётах; - `DOCUMENT_B2B_SALES` — отчёт о продажах юридическим лицам; - `COMPENSATION_REPORT` — отчёт о компенсациях; - `DECOMPENSATION_REPORT` — отчёт о декомпенсациях; - `MARKED_PRODUCTS_SALES` — отчёт по продажам маркированных товаров; - `SELLER_PLACEMENT_BY_PRODUCTS` — отчёт о стоимости размещения по товарам; - `SELLER_… |
| result.status | string |  | Статус генерации отчёта: - `waiting` — в очереди на обработку, - `processing` — обрабатывается, - `success` — отчёт успешно создан, - `failed` — ошибка при создании отчёта. |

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
