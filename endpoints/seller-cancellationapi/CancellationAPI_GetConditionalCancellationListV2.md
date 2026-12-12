---
spec: seller
path: /v2/conditional-cancellation/list
method: POST
operation_id: CancellationAPI_GetConditionalCancellationListV2
tags: [CancellationAPI]
deprecated: false
---

# POST /v2/conditional-cancellation/list

**operationId:** `CancellationAPI_GetConditionalCancellationListV2`  
**Теги:** CancellationAPI  
**Статус:** актуален

**Получить список заявок на отмену rFBS**

Метод для получения списка заявок на отмену rFBS-заказов.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v2GetConditionalCancellationListV2Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filters.cancellation_initiator | array<v2CancellationInitiatorEnum> |  | Инициатор отмены: - `SELLER` — продавец, - `CLIENT` — покупатель, - `OZON` — Ozon, - `SYSTEM` — система, - `DELIVERY` — служба доставки. |
| filters.cancellation_initiator | array<v2CancellationInitiatorEnum> |  | Инициатор отмены: - `SELLER` — продавец, - `CLIENT` — покупатель, - `OZON` — Ozon, - `SYSTEM` — система, - `DELIVERY` — служба доставки. |
| filters.posting_number | array<string> |  | Фильтр по номеру отправления. |
| filters.state | object (v2CancellationStateEnumFilters) |  | Фильтр по статусу заявки на отмену: - `ALL` — заявки в любом статусе, - `ON_APPROVAL` — заявки на рассмотрении, - `APPROVED` — подтверждённые заявки, - `REJECTED` — отклонённые заявки. |
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. Оставьте это поле пустым при выполнении первого запроса. Чтобы получить следующие значения, укажите `last_id` из ответа предыдущего запроса. |
| limit | integer (int32) | да | Количество заявок в ответе. |
| with.counter | boolean |  | Признак, что в ответе нужно вывести счётчик заявок в статусе `ON_APPROVAL`. |

## Ответы

### 200 — Список заявок на отмену

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| counter | integer (int64) |  | Счётчик заявок в статусе `ON_APPROVAL`. |
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. Чтобы получить следующие значения, передайте полученное значение в следующем запросе в параметре `last_id`. |
| result | array<GetConditionalCancellationListV2ResponseResult> |  | Информация о заявках на отмену. |
| result[].approve_comment | string |  | Комментарий, оставленный при подтверждении или отклонении заявки на отмену. |
| result[].approve_date | string (date-time) |  | Дата подтверждения или отклонения заявки на отмену. |
| result[].auto_approve_date | string (date-time) |  | Дата, после которой заявка будет автоматически подтверждена. |
| result[].cancellation_id | integer (int64) |  | Идентификатор заявки на отмену. |
| result[].cancellation_initiator | object (v2CancellationInitiatorEnum) |  |  |
| result[].cancellation_reason.id | integer (int64) |  | Идентификатор причины отмены. |
| result[].cancellation_reason.name | string |  | Название причины отмены. |
| result[].cancellation_reason_message | string |  | Комментарий к заявке на отмену, введённый инициатором отмены вручную. |
| result[].cancelled_at | string (date-time) |  | Дата создания заявки на отмену. |
| result[].order_date | string (date-time) |  | Дата создания заказа. |
| result[].posting_number | string |  | Номер отправления. |
| result[].source_id | integer (int64) |  | Предыдущий идентификатор заявки на отмену. Используется для поддержания обратной совместимости. |
| result[].state.id | integer (int64) |  | Идентификатор статуса. |
| result[].state.name | string |  | Название статуса. |
| result[].state.state | object (v2CancellationStateEnum) |  |  |
| result[].tpl_integration_type | string |  | Тип интеграции со службой доставки. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
