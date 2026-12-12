---
spec: seller
path: /v1/actions/discounts-task/list
method: POST
operation_id: promos_task_list
tags: [Promos]
deprecated: false
---

# POST /v1/actions/discounts-task/list

**operationId:** `promos_task_list`  
**Теги:** Promos  
**Статус:** актуален

**Список заявок на скидку**

Метод устаревает и будет отключён в будущем. Переключитесь на /v2/actions/discounts-task/list . Метод для получения списка товаров, которые покупатели хотят купить со скидкой.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1GetDiscountTaskListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| status | object (v1DiscountTaskStatus) | да |  |
| page | integer (uint64) | да | Страница, с которой нужно выгрузить список заявок на скидку. |
| limit | integer (uint64) | да | Максимальное количество заявок на странице. |

## Ответы

### 200 — Список заявок

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<v1GetDiscountTaskListResponseTask> |  | Список заявок. |
| result[].id | integer (uint64) |  | Идентификатор заявки. |
| result[].created_at | string (date-time) |  | Дата создания заявки. |
| result[].end_at | string (date-time) |  | Время окончания действия заявки. |
| result[].edited_till | string (date-time) |  | Время для изменения решения. |
| result[].status | string |  | Статус заявки. |
| result[].customer_name | string |  | Имя покупателя. |
| result[].sku | integer (uint64) |  | Идентификатор товара в системе Ozon — SKU. |
| result[].user_comment | string |  | Комментарий покупателя к заявке. |
| result[].seller_comment | string |  | Комментарий продавца к заявке. |
| result[].requested_price | number (double) |  | Цена по заявке. |
| result[].approved_price | number (double) |  | Одобренная цена. |
| result[].original_price | number (double) |  | Цена товара до всех скидок. |
| result[].discount | number (double) |  | Скидка в рублях. |
| result[].discount_percent | number (double) |  | Скидка в процентах. |
| result[].base_price | number (double) |  | Базовая цена, по которой товар продаётся на Ozon, если не участвует в акции. |
| result[].min_auto_price | number (double) |  | Минимальное значение цены после автоприменения скидок и акций. |
| result[].prev_task_id | integer (uint64) |  | Идентификатор предыдущей заявки от покупателя по этому товару. |
| result[].is_damaged | boolean |  | Является ли товар уценённым. `true`, если уценённый. |
| result[].moderated_at | string (date-time) |  | Дата модерации: просмотра, одобрения или отклонения заявки. |
| result[].approved_discount | number (double) |  | Скидка в рублях, которую одобрил продавец. Передайте значение `0`, если продавец не одобрял заявку. |
| result[].approved_discount_percent | number (double) |  | Скидка в процентах, которую одобрил продавец. Передайте значение `0`, если продавец не одобрял заявку. |
| result[].is_purchased | boolean |  | Покупал ли пользователь товар. `true`, если покупал. |
| result[].is_auto_moderated | boolean |  | Была ли заявка промодерирована автоматически. `true`, если модерация была автоматической. |
| result[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| result[].email | string |  | Электронный адрес сотрудника продавца, который обработал заявку. |
| result[].last_name | string |  | Фамилия сотрудника продавца, который обработал заявку. |
| result[].first_name | string |  | Имя сотрудника продавца, который обработал заявку. |
| result[].patronymic | string |  | Отчество сотрудника продавца, который обработал заявку. |
| result[].approved_quantity_min | integer (uint64) |  | Минимальное одобренное количество товаров. |
| result[].approved_quantity_max | integer (uint64) |  | Максимальное одобренное количество товаров. |
| result[].requested_quantity_min | integer (uint64) |  | Запрошенное минимальное количество товаров. |
| result[].requested_quantity_max | integer (uint64) |  | Запрошенное максимальное количество товаров. |
| result[].requested_price_with_fee | number (double) |  | Цена по заявке с региональной наценкой. |
| result[].approved_price_with_fee | number (double) |  | Одобренная цена с региональной наценкой. |
| result[].approved_price_fee_percent | number (double) |  | Региональная наценка в процентах. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
