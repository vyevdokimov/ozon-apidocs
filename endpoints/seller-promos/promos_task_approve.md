---
spec: seller
path: /v1/actions/discounts-task/approve
method: POST
operation_id: promos_task_approve
tags: [Promos]
deprecated: false
---

# POST /v1/actions/discounts-task/approve

**operationId:** `promos_task_approve`  
**Теги:** Promos  
**Статус:** актуален

**Согласовать заявку на скидку**

Вы можете согласовывать заявки в статусах: `NEW` — новые, `SEEN` — просмотренные.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1ApproveDiscountTasksRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| tasks | array<v1ApproveDiscountTasksRequestTask> | да | Список заявок. |
| tasks[].id | integer (uint64) | да | Идентификатор заявки. Можно получить с помощью метода [/v1/actions/discounts-task/list](#operation/promos_task_list). |
| tasks[].approved_price | number (double) | да | Согласованная цена. |
| tasks[].seller_comment | string |  | Комментарий продавца к заявке. |
| tasks[].approved_quantity_min | integer (uint64) | да | Одобренное минимальное количество товаров. |
| tasks[].approved_quantity_max | integer (uint64) | да | Одобренное максимальное количество товаров. |

## Ответы

### 200 — Заявки согласованы

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.fail_details | array<ApproveDeclineDiscountTasksResponseFailDetail> |  | Ошибки при создании заявки. |
| result.fail_details[].task_id | integer (uint64) |  | Идентификатор заявки. |
| result.fail_details[].error_for_user | string |  | Текст ошибки. |
| result.success_count | integer (int32) |  | Количество заявок с успешной сменой статуса. |
| result.fail_count | integer (int32) |  | Количество заявок, у которых не удалось сменить статус. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
