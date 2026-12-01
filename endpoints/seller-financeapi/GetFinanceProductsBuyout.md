---
spec: seller
path: /v1/finance/products/buyout
method: POST
operation_id: GetFinanceProductsBuyout
tags: [FinanceAPI]
deprecated: false
---

# POST /v1/finance/products/buyout

**operationId:** `GetFinanceProductsBuyout`  
**Теги:** FinanceAPI  
**Статус:** актуален

**Отчёт о выкупленных товарах**

Возвращает отчёт о товарах, которые выкупил Ozon. Соответствует разделу **Финансы → Документы → УПД по сделкам с юр. лицами → УПД по выкупленным товарам** в личном кабинете. [Подробнее о выкупе товаров в Базе знаний](https://seller-edu.ozon.ru/commissions-tariffs/commissions-tariffs-ozon/prodaji-tovarov-v-eaes-i-drugie-strany?search=выкупленные+товары)

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1GetFinanceProductsBuyoutRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_from | string | да | Дата, с которой будут данные в отчёте. |
| date_to | string | да | Дата, по которую будут данные в отчёте. Максимальный период — 31 день. |

## Ответы

### 200 — Отчёт по выкупленным товарам

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| products | array<GetFinanceProductsBuyoutResponseProduct> |  | Список выкупленных товаров |
| products[].amount | number (float) |  | Сумма к начислению. |
| products[].buyout_price | number (float) |  | Цена выкупа товара с НДС. |
| products[].deduction_by_category_percent | number (float) |  | Скидка по категории в процентах. |
| products[].name | string |  | Название товара. |
| products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| products[].posting_number | string |  | Номер отправления. |
| products[].quantity | integer (int32) |  | Количество товара. |
| products[].seller_price_per_instance | number (float) |  | Цена продавца с учётом скидки. |
| products[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| products[].vat_percent | integer (int32) |  | Ставка НДС для товара в процентах. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
