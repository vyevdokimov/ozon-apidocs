---
spec: seller
path: /v1/actions
method: GET
operation_id: Promos
tags: [Promos]
deprecated: false
---

# GET /v1/actions

**operationId:** `Promos`  
**Теги:** Promos  
**Статус:** актуален

**Список акций**

Метод для получения списка акций Ozon, в которых можно участвовать. [Подробнее об акциях Ozon](https://seller-edu.ozon.ru/ceny-i-akcii/akcii-skidki-i-kupony/promo)

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Список акций

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<GetSellerActionsV1ResponseAction> |  | Результаты запроса. |
| result[].id | number (double) |  | Идентификатор акции. |
| result[].title | string |  | Название акции. |
| result[].action_type | string |  | Тип акции. |
| result[].description | string |  | Описание акции. |
| result[].date_start | string |  | Дата начала акции. |
| result[].date_end | string |  | Дата окончания акции. |
| result[].auto_add_dates | array<string> |  | Дата и время автодобавления товаров в акцию. |
| result[].freeze_date | string |  | Дата приостановки акции. Если поле заполнено, продавец не может повышать цены, изменять список товаров и уменьшать количество единиц товаров в акции. Продавец может понижать цены и увеличивать количество единиц товара в акции. |
| result[].potential_products_count | number (double) |  | Количество товаров, доступных для акции. |
| result[].participating_products_count | number (double) |  | Количество товаров, которые участвуют в акции. |
| result[].is_participating | boolean |  | Участвуете вы в этой акции или нет. |
| result[].is_voucher_action | boolean |  | Признак, что для участия в акции покупателям нужен промокод. |
| result[].banned_products_count | number (double) |  | Количество заблокированных товаров. |
| result[].with_targeting | boolean |  | Признак, что акция с целевой аудиторией. |
| result[].order_amount | number (double) |  | Сумма заказа. |
| result[].discount_type | string |  | Тип скидки. |
| result[].discount_value | number (double) |  | Размер скидки. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
