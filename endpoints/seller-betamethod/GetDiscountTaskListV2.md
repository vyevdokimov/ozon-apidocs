---
spec: seller
path: /v2/actions/discounts-task/list
method: POST
operation_id: GetDiscountTaskListV2
tags: [BetaMethod]
deprecated: false
---

# POST /v2/actions/discounts-task/list

**operationId:** `GetDiscountTaskListV2`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить список заявок на скидку**

Возвращает список товаров, которые покупатели хотят купить со скидкой. Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1856-Novye-metody-dlia-raboty-s-polucheniem-Spiska-zaiavok-na-skidku/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2GetDiscountTaskListV2Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. При первом запросе оставьте это поле пустым. |
| limit | integer (int64) |  | Максимальное количество заявок на странице. |
| status | object (v2GetDiscountTaskListV2RequestDiscountTaskStatusEnum) |  |  |

## Ответы

### 200 — Список заявок

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| tasks | array<GetDiscountTaskListV2ResponseTask> |  | Список заявок. |
| tasks[].approved_discount | number (double) |  | Скидка в рублях, которую одобрил продавец. Передайте значение `0`, если продавец не одобрил заявку. |
| tasks[].approved_price | number (double) |  | Одобренная цена. |
| tasks[].approved_quantity_max | integer (uint64) |  | Максимальное одобренное количество товаров. |
| tasks[].auto_moderated_info.max_percent | number (double) |  | Максимальная скидка для одобрения. |
| tasks[].auto_moderated_info.max_price | number (double) |  | Цена в заявке. |
| tasks[].auto_moderated_info.min_percent | number (double) |  | Минимальная скидка для одобрения. |
| tasks[].auto_moderated_info.min_price | number (double) |  | Минимальная цена для одобрения. |
| tasks[].created_at | string (date-time) |  | Дата создания заявки. |
| tasks[].edited_till | string (date-time) |  | Время для изменения решения. |
| tasks[].edited_till_duration | integer (uint64) |  | Время для изменения решения в секундах. |
| tasks[].email | string |  | Электронный адрес сотрудника продавца, который обработал заявку. |
| tasks[].end_at | string (date-time) |  | Время окончания действия заявки. |
| tasks[].end_at_duration | integer (uint64) |  | Время окончания действия заявки в секундах. |
| tasks[].first_name | string |  | Имя сотрудника продавца, который обработал заявку. |
| tasks[].id | integer (uint64) |  | Идентификатор заявки. |
| tasks[].is_auto_moderated | boolean |  | `true`, если модерация была автоматической. |
| tasks[].last_name | string |  | Фамилия сотрудника продавца, который обработал заявку. |
| tasks[].min_auto_price | number (double) |  | Минимальное значение цены после автоприменения скидок и акций. |
| tasks[].moderated_at | string (date-time) |  | Дата модерации: просмотра, одобрения или отклонения заявки. |
| tasks[].name | string |  | Название товара. |
| tasks[].original_price | number (double) |  | Цена товара до всех скидок. |
| tasks[].patronymic | string |  | Отчество сотрудника продавца, который обработал заявку. |
| tasks[].reduction_factor | number (double) |  | Разница между ценой пользователя и продавца в момент создания заявки. |
| tasks[].requested_discount | number (double) |  | Скидка в процентах. |
| tasks[].requested_price | number (double) |  | Цена по заявке. |
| tasks[].requested_quantity_max | integer (uint64) |  | Запрошенное максимальное количество товаров. |
| tasks[].sku | integer (uint64) |  | Идентификатор товара в системе Ozon — SKU. |
| tasks[].status | object (GetDiscountTaskListV2ResponseTaskDiscountTaskStatusEnum) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
