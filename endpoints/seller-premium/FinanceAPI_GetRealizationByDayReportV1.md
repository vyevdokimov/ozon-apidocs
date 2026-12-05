---
spec: seller
path: /v1/finance/realization/by-day
method: POST
operation_id: FinanceAPI_GetRealizationByDayReportV1
tags: [Premium]
deprecated: false
---

# POST /v1/finance/realization/by-day

**operationId:** `FinanceAPI_GetRealizationByDayReportV1`  
**Теги:** Premium  
**Статус:** актуален

**Отчёт о реализации товаров за день**

Доступно для продавцов с подпиской [Premium Plus](https://seller-edu.ozon.ru/seller-rating/about-rating/subscription-premium-plus) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro). Возвращает данные о суммах реализации из [отчёта о реализации товаров](#operation/FinanceAPI_GetRealizationReportV2) за день. Отмены и невыкупы не включаются. Данные доступны не более чем за 32 календарных дня от текущей даты.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetRealizationReportByDayRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| day | integer (int32) | да | День. |
| month | integer (int32) | да | Месяц. |
| year | integer (int32) | да | Год. |

## Ответы

### 200 — Отчёт о реализации за день

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| rows | array<GetRealizationReportByDayResponseRow> |  | Таблица отчёта. |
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
| rows[].rowNumber | integer (int32) |  | Номер строки в отчёте. |
| rows[].seller_price_per_instance | number (double) |  | Цена продавца с учётом скидки. |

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
