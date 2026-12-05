---
spec: seller
path: /v1/analytics/local-sale/total
method: POST
operation_id: AnalyticsLocalSaleTotal
tags: [BetaMethod]
deprecated: false
---

# POST /v1/analytics/local-sale/total

**operationId:** `AnalyticsLocalSaleTotal`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить общую информацию о локальности продаж**

Метод соответствует разделу [**Аналитика → Планирование поставок → Локальность продаж**](https://seller.ozon.ru/app/analytics/sales-geography/local-packaging). Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2335-Novye-beta-metody-dlia-polucheniia-lokalnosti-prodazh/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `analytics.v1.AnalyticsLocalSaleTotalRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| overpayment_items.count | integer (int32) |  | Количество товаров в ответе. |
| overpayment_items.with_top_overpayment_items | boolean |  | `true`, чтобы получить товары с наибольшей переплатой. |
| period.from | string ( YYYY-MM-DD) | да | Начало периода. |
| period.to | string ( YYYY-MM-DD) | да | Конец периода. |

## Ответы

### 200 — Информация о локальности продаж

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| fbo_quantity | integer (int64) |  | Количество товаров, которые продаются по схеме FBO. |
| local_data.index | number (double) |  | Индекс локальных продаж в процентах. |
| local_data.local_quantity | integer (int64) |  | Количество товаров, которые доставили локально. |
| local_data.total_quantity | integer (int64) |  | Общее количество товаров. |
| overpayment.delta | number (double) |  | Разница с тарифом для локальной продажи. |
| overpayment.non_local_delivery | number (double) |  | Наценка за нелокальную продажу. |
| overpayment.total | number (double) |  | Общая переплата. |
| overpayment_items | array<analytics.v1.AnalyticsLocalSaleTotalResponse.OverpaymentItem> |  | Товары с наибольшей переплатой. |
| overpayment_items[].delivery_schema | array<analytics.v1.AnalyticsLocalSaleTotalResponse.OverpaymentItem.DeliverySchema.Enum> |  | Схема продажи: - `FBO`, - `FBS`. |
| overpayment_items[].delivery_schema | array<analytics.v1.AnalyticsLocalSaleTotalResponse.OverpaymentItem.DeliverySchema.Enum> |  | Схема продажи: - `FBO`, - `FBS`. |
| overpayment_items[].image | string |  | Ссылка на изображение товара. |
| overpayment_items[].name | string |  | Название товара. |
| overpayment_items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| overpayment_items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| overpayment_items[].total_overpayment | number (double) |  | Общая переплата по всем товарам. |
| overpayment_reasons | array<analytics.v1.AnalyticsLocalSaleTotalResponse.OverpaymentReason> |  | Причины переплат за логистику. |
| overpayment_reasons[].amount | number (double) |  | Сумма переплаты. |
| overpayment_reasons[].quantity | integer (int64) |  | Количество товаров. |
| overpayment_reasons[].reason | object (analytics.v1.AnalyticsLocalSaleTotalResponse.OverpaymentReason.Reason.Enum) |  |  |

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
