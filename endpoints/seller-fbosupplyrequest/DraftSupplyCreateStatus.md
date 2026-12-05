---
spec: seller
path: /v2/draft/supply/create/status
method: POST
operation_id: DraftSupplyCreateStatus
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v2/draft/supply/create/status

**operationId:** `DraftSupplyCreateStatus`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Получить информацию о создании заявки на поставку**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2DraftSupplyCreateStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| draft_id | integer (int64) | да | Идентификатор черновика. Получите значение параметра методом [/v2/draft/supply/create](#operation/DraftSupplyCreate). |

## Ответы

### 200 — Информация о создании заявки на поставку

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error_reasons | array<v2DraftSupplyCreateStatusResponseErrorReasonEnum> |  | Причина ошибки: - `UNSPECIFIED` — не определена; - `SOME_SERVICE_ERROR` — ошибка при редактировании поставки; - `ORDER_SKU_LIMIT` — количество товаров в поставке больше 5000; - `INVALID_QUANTITY_OR_QUANT` — некорректное количество товара или грузомест; - `ORDER_ALREADY_CREATED` — заказ уже создан; - `ORDER_CREATION_IN_PROGRESS` — создание заказа в процессе; - `DRAFT_DOES_NOT_EXIST` — черновик не существует; - `CONTRACTOR_CAN_NOT_CREATE_ORDER` — контрагент не может создать заказ; - `INACTIVE_CONTRACT` — нельзя редактировать состав поставки с неактивным договором; - `DRAFT_INCORRECT_STATE` — не… |
| error_reasons | array<v2DraftSupplyCreateStatusResponseErrorReasonEnum> |  | Причина ошибки: - `UNSPECIFIED` — не определена; - `SOME_SERVICE_ERROR` — ошибка при редактировании поставки; - `ORDER_SKU_LIMIT` — количество товаров в поставке больше 5000; - `INVALID_QUANTITY_OR_QUANT` — некорректное количество товара или грузомест; - `ORDER_ALREADY_CREATED` — заказ уже создан; - `ORDER_CREATION_IN_PROGRESS` — создание заказа в процессе; - `DRAFT_DOES_NOT_EXIST` — черновик не существует; - `CONTRACTOR_CAN_NOT_CREATE_ORDER` — контрагент не может создать заказ; - `INACTIVE_CONTRACT` — нельзя редактировать состав поставки с неактивным договором; - `DRAFT_INCORRECT_STATE` — не… |
| order_id | integer (int64) |  | Идентификатор заявки на поставку. |
| status | object (v2DraftSupplyCreateStatusResponseStatusEnum) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
