---
spec: seller
path: /v1/analytics/manage/stocks
method: POST
operation_id: AnalyticsAPI_ManageStocks
tags: [BetaMethod]
deprecated: false
---

# POST /v1/analytics/manage/stocks

**operationId:** `AnalyticsAPI_ManageStocks`  
**Теги:** BetaMethod  
**Статус:** актуален

**Управление остатками**

22 января 2026 года метод будет отключён. Переключитесь на /v1/analytics/stocks . Используйте метод, чтобы узнать, сколько товаров осталось на складах FBO. Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1106-Razdel-upravleniia-ostatkami-analytics-manage-stocks) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1AnalyticsManageStocksRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.skus | array<string> |  | Идентификаторы товаров в системе Ozon — SKU. |
| filter.stock_types | array<string> |  | Тип оставшегося на складе товара: - `STOCK_TYPE_VALID` — валидный сток. Остаток товара, доступного для продажи. - `STOCK_TYPE_WAITING_DOCS` — превалидный сток. Остаток товара, который Ozon не может продавать, пока продавец не прислал в Ozon документы по обязательной маркировке. Товар перейдёт в валидный сток, когда документы будут подписаны. - `STOCK_TYPE_EXPIRING` — предпросрок. Остаток товара, который снят с полки, но срок годности формально не истёк. - `STOCK_TYPE_DEFECT` — брак. Остаток товара, который находится на складах Ozon, но повреждён. |
| filter.warehouse_ids | array<string> |  | Идентификаторы складов. |
| limit | integer (int32) |  | Количество значений в ответе. |
| offset | integer (int32) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, ответ начнётся с 11-го найденного элемента. |

## Ответы

### 200 — Информация об остатках

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<v1AnalyticsManageStocksResponseItem> |  | Товары. |
| items[].defect_stock_count | integer (int64) |  | Остаток дефектного товара, шт. |
| items[].expiring_stock_count | integer (int64) |  | Остаток товара с истекающим сроком годности, шт. |
| items[].name | string |  | Название товара. |
| items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| items[].valid_stock_count | integer (int64) |  | Остаток товара, доступного для продажи. |
| items[].waitingdocs_stock_count | integer (int64) |  | Остаток товара, ожидающего документы. |
| items[].warehouse_name | string |  | Название склада. |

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
