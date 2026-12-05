---
spec: seller
path: /v1/analytics/turnover/stocks
method: POST
operation_id: AnalyticsAPI_StocksTurnover
tags: [AnalyticsAPI]
deprecated: false
---

# POST /v1/analytics/turnover/stocks

**operationId:** `AnalyticsAPI_StocksTurnover`  
**Теги:** AnalyticsAPI  
**Статус:** актуален

**Оборачиваемость товара**

Используйте метод, чтобы узнать оборачиваемость товара и количество дней, на которое хватит текущего остатка. Метод соответствует разделу [**FBO -> Управление остатками**](https://seller.ozon.ru/app/supply/stocks-management) в личном кабинете. Вы можете делать не больше 1 запроса в минуту по одному кабинету `Client-Id`. Если вы запрашиваете список товаров по `sku`, параметры `limit` и `offset` необязательны.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1AnalyticsTurnoverStocksRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| limit | integer (int32) |  | Количество значений в ответе. |
| offset | integer (int32) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, ответ начнётся с 11-го найденного элемента. |
| sku | array<string> |  | Идентификаторы товаров в системе Ozon — SKU. |

## Ответы

### 200 — Информация об оборачиваемости

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<v1AnalyticsTurnoverStocksResponseItem> |  | Товары. |
| items[].ads | number (double) |  | Среднесуточное количество проданных единиц товара за последние 60 дней. |
| items[].current_stock | integer (int64) |  | Остаток товара, шт. |
| items[].idc | number (double) |  | На сколько дней хватит остатка товара с учётом среднесуточных продаж. |
| items[].idc_grade | string |  | Уровень остатка товара: - `GRADES_NONE` — ожидаются поставки; - `GRADES_NOSALES` — нет продаж; - `GRADES_GREEN` — зелёный, «хороший»; - `GRADES_YELLOW` — жёлтый, «средний»; - `GRADES_RED` — красный, «плохой»; - `GRADES_CRITICAL` — критический. |
| items[].name | string |  | Название товара. |
| items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| items[].turnover | number (double) |  | Фактическая оборачиваемость в днях. |
| items[].turnover_grade | string |  | Уровень оборачиваемости: - `GRADES_NONE` — ожидаются поставки; - `GRADES_NOSALES` — нет продаж; - `GRADES_GREEN` — зелёный, «хороший»; - `GRADES_YELLOW` — жёлтый, «средний»; - `GRADES_RED` — красный, «плохой»; - `GRADES_CRITICAL` — критический. |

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
