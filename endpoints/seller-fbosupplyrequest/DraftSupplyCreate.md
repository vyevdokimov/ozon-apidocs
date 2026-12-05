---
spec: seller
path: /v2/draft/supply/create
method: POST
operation_id: DraftSupplyCreate
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v2/draft/supply/create

**operationId:** `DraftSupplyCreate`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Создать заявку на поставку по черновику**

Вы можете создавать заявку на поставку по черновику: - 2 раза в минуту; - 50 раз в час; - 500 раз в день. Если превысите лимит, вернётся ошибка 429.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2DraftSupplyCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| draft_id | integer (int64) | да | Идентификатор черновика из метода [/v2/draft/create/info](#operation/DraftCreateInfo). |
| selected_cluster_warehouses | array<v2DraftSupplyCreateRequestSelectedClusterWarehouse> | да | Информация о кластере и складах в нём. Можно передать один кластер для кросс-докинговой и прямой поставки или список всех кластеров для поставки в несколько кластеров. |
| selected_cluster_warehouses[].macrolocal_cluster_id | integer (int64) | да | Идентификатор кластера размещения. |
| selected_cluster_warehouses[].storage_warehouse_id | integer (int64) | да | Идентификатор склада размещения. Получите значение параметра методом [/v2/draft/create/info](#operation/DraftCreateInfo). Только для поставок с типом `DIRECT`. |
| timeslot.from_in_timezone | string |  | Начало таймслота. |
| timeslot.to_in_timezone | string |  | Конец таймслота. |
| supply_type | string | да | Тип поставки: - `CROSSDOCK` — кросс-докинг; - `DIRECT` — прямая; - `MULTI_CLUSTER` — для нескольких кластеров. |

## Ответы

### 200 — Заявка создана

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| draft_id | integer (int64) |  | Идентификатор черновика. |
| error_reasons | array<v2DraftSupplyCreateResponseErrorReasonEnum> |  | Причина ошибки: - `UNSPECIFIED` — не определена; - `SOME_SERVICE_ERROR` — ошибка при редактировании поставки; - `ORDER_SKU_LIMIT` — количество товаров в поставке больше 5000; - `INVALID_QUANTITY_OR_QUANT` — некорректное количество товара или грузомест; - `ORDER_ALREADY_CREATED` — заказ уже создан; - `ORDER_CREATION_IN_PROGRESS` — создание заказа в процессе; - `DRAFT_DOES_NOT_EXIST` — черновик не существует; - `CONTRACTOR_CAN_NOT_CREATE_ORDER` — контрагент не может создать заказ; - `INACTIVE_CONTRACT` — нельзя редактировать состав поставки с неактивным договором; - `DRAFT_INCORRECT_STATE` — не… |
| error_reasons | array<v2DraftSupplyCreateResponseErrorReasonEnum> |  | Причина ошибки: - `UNSPECIFIED` — не определена; - `SOME_SERVICE_ERROR` — ошибка при редактировании поставки; - `ORDER_SKU_LIMIT` — количество товаров в поставке больше 5000; - `INVALID_QUANTITY_OR_QUANT` — некорректное количество товара или грузомест; - `ORDER_ALREADY_CREATED` — заказ уже создан; - `ORDER_CREATION_IN_PROGRESS` — создание заказа в процессе; - `DRAFT_DOES_NOT_EXIST` — черновик не существует; - `CONTRACTOR_CAN_NOT_CREATE_ORDER` — контрагент не может создать заказ; - `INACTIVE_CONTRACT` — нельзя редактировать состав поставки с неактивным договором; - `DRAFT_INCORRECT_STATE` — не… |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
