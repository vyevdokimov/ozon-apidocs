---
spec: seller
path: /v1/actions/discounts-task/decline
method: POST
operation_id: promos_task_decline
tags: [Promos]
deprecated: false
---

# POST /v1/actions/discounts-task/decline

**operationId:** `promos_task_decline`  
**Теги:** Promos  
**Статус:** актуален

**Отклонить заявку на скидку**

Вы можете отклонить заявки в статусах: `NEW` — новые, `SEEN` — просмотренные.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1DeclineDiscountTasksRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| tasks | array<v1DeclineDiscountTasksRequestTask> | да | Список заявок. |
| tasks[].id | integer (uint64) | да | Идентификатор заявки. |
| tasks[].seller_comment | string |  | Комментарий продавца к заявке. |

## Ответы

### 200 — Заявки отклонены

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
