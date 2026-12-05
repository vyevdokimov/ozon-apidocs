---
spec: seller
path: /v1/report/postings/create
method: POST
operation_id: ReportAPI_CreateCompanyPostingsReport
tags: [ReportAPI]
deprecated: false
---

# POST /v1/report/postings/create

**operationId:** `ReportAPI_CreateCompanyPostingsReport`  
**Теги:** ReportAPI  
**Статус:** актуален

**Отчёт об отправлениях**

Отчёт об отправлениях с информацией по заказам: - статусы заказов, - дата начала обработки, - номера заказов, - номера отправлений, - стоимость отправлений, - содержимое отправлений. Соответствует разделу **FBO → Заказы со склада Ozon** и **FBS → Заказы с моих складов → CSV** в личном кабинете.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `reportCreateCompanyPostingsReportRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.cancel_reason_id | array<integer> |  | Идентификатор причины отмены. |
| filter.delivery_schema | array<string> | да | Схема работы — FBO или FBS. За один запрос вы можете передать только одно значение: * `fbo` — чтобы получить отчёт по схеме FBO, * `fbs` — чтобы получить отчёт по схеме FBS. |
| filter.offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| filter.processed_at_from | string (date-time) | да | Время, когда заказ попал в обработку. |
| filter.processed_at_to | string (date-time) | да | Время, когда заказ появился в личном кабинете. |
| filter.sku | array<integer> |  | Идентификатор товара в системе Ozon — SKU. |
| filter.status_alias | array<string> |  | Текст статуса. |
| filter.statuses | array<integer> |  | Числовой статус. |
| filter.title | string |  | Название товара. |
| filter.warehouse_id | array<integer> |  | Идентификатор склада. |
| filter.delivery_method_id | array<integer> |  | Идентификатор способа доставки. Получите методом [/v1/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodList). |
| filter.is_express | bool |  | Экспресс-доставка: - `true` — только отправления с доставкой Ozon Express; - `false` — только отправления без доставки Ozon Express. Если ничего не передать, вернутся все отправления. |
| language | object (reportLanguage) |  |  |
| with.additional_data | boolean |  | `true`, чтобы добавить в ответ дополнительную информацию. |
| with.analytics_data | boolean |  | `true`, чтобы добавить в ответ аналитику. Передайте значение `filter.delivery_schema = fbs`, иначе вернётся ошибка. |
| with.customer_data | boolean |  | `true`, чтобы добавить в ответ информацию о покупателе. |
| with.jewelry_codes | boolean |  | `true`, чтобы добавить в ответ информацию о ювелирных изделиях. |

## Ответы

### 200 — Отчёт об отправлениях

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.code | string |  | Уникальный идентификатор отчёта. По нему вы можете получить отчёт в течение 3 дней после запроса. Чтобы получить отчёт, передайте это значение в метод [/v1/report/info](#operation/ReportAPI_ReportInfo). |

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
