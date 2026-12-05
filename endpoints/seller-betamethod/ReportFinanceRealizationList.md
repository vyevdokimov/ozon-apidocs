---
spec: seller
path: /v1/report/finance/realization/list
method: POST
operation_id: ReportFinanceRealizationList
tags: [BetaMethod]
deprecated: false
---

# POST /v1/report/finance/realization/list

**operationId:** `ReportFinanceRealizationList`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить список номеров отчётов о реализации товаров**

Отчёты доступны с настоящего времени по сентябрь 2023 года включительно. Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2481-Novye-metody-dlia-polucheniia-otcheta-o-realizatsii-i-pozakaznnogo-otchet-o-realizatsii/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `report.v1.ReportFinanceRealizationListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| from | string | да | Дата начала отчётного периода. |
| to | string | да | Дата окончания отчётного периода. Максимальный период — 31 день. |

## Ответы

### 200 — Список номеров отчётов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| reports | array<report.v1.ReportFinanceRealizationListResponse.Report> |  | Список отчётов. |
| reports[].from | string |  | Начало отчётного периода. |
| reports[].number | string |  | Номер отчёта. Получите идентификатор: - отчёта о реализации товаров — методом [/v1/report/finance/realization/number/create](#operation/CreateFinanceRealizationNumberReport); - позаказного отчёта о реализации товаров — методом [/v1/report/finance/realization/number/posting/create](#operation/CreateFinanceRealizationNumberPostingReport). |
| reports[].to | string |  | Конец отчётного периода. |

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
