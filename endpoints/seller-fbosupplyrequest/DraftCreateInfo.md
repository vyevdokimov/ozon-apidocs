---
spec: seller
path: /v2/draft/create/info
method: POST
operation_id: DraftCreateInfo
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v2/draft/create/info

**operationId:** `DraftCreateInfo`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Получить информацию о черновике заявки на поставку**

Вы можете создавать черновики заявки на поставку 2 раза в минуту и 50 раз в час. Если превысите лимит, вернётся ошибка 429.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2DraftCreateInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| draft_id | integer (int64) | да | Идентификатор черновика из методов [/v1/draft/crossdock/create](#operation/DraftCrossdockCreate), [/v1/draft/direct/create](#operation/DraftDirectCreate) или [/v1/draft/multi-cluster/create](#operation/DraftMultiClusterCreate). |

## Ответы

### 200 — Информация о черновике

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| clusters | array<DraftCreateInfoResponseCluster> |  | Кластеры. |
| clusters[].cluster_name | string |  | Название кластера. |
| clusters[].macrolocal_cluster_id | integer (int64) |  | Идентификатор кластера размещения. |
| clusters[].supply_type | string |  | Тип поставки: - `CROSSDOCK` — кросс-докинг; - `DIRECT` — прямая; - `MULTI_CLUSTER` — для нескольких кластеров. |
| clusters[].warehouses | array<ClusterWarehouse> |  | Склады размещения. |
| clusters[].warehouses | array<ClusterWarehouse> |  | Склады размещения. |
| errors | array<DraftCreateInfoResponseError> |  | Ошибки. |
| errors[].error_message | object (ErrorErrorMessageEnum) |  |  |
| errors[].error_reasons | array<DraftCreateInfoResponseErrorErrorReasonEnum> |  | Причина ошибки: - `UNSPECIFIED` — не определена; - `ALL_ITEMS_COUNT_INVALID` — в товарном составе больше 5000 SKU; - `ALL_ITEMS_VOLUME_INVALID` — в товарном составе объём товаров больше 100 000 литров; - `ALL_BUNDLES_EMPTY` — товарные составы пустые; - `HAS_EMPTY_BUNDLE` — минимум 1 товарный состав в черновике пустой; - `DISABLED_FOR_SELLER` — отгрузка курьером отключена для продавца; - `NO_ACTIVE_SELLER_WAREHOUSE` — нет хотя бы 1 активного склада продавца; - `INVALID_SELLER_WAREHOUSE` — склад продавца недоступен; - `MINIMUM_VOLUME_IN_LITRES_INVALID` — товарный состав слишком маленький для то… |
| errors[].error_reasons | array<DraftCreateInfoResponseErrorErrorReasonEnum> |  | Причина ошибки: - `UNSPECIFIED` — не определена; - `ALL_ITEMS_COUNT_INVALID` — в товарном составе больше 5000 SKU; - `ALL_ITEMS_VOLUME_INVALID` — в товарном составе объём товаров больше 100 000 литров; - `ALL_BUNDLES_EMPTY` — товарные составы пустые; - `HAS_EMPTY_BUNDLE` — минимум 1 товарный состав в черновике пустой; - `DISABLED_FOR_SELLER` — отгрузка курьером отключена для продавца; - `NO_ACTIVE_SELLER_WAREHOUSE` — нет хотя бы 1 активного склада продавца; - `INVALID_SELLER_WAREHOUSE` — склад продавца недоступен; - `MINIMUM_VOLUME_IN_LITRES_INVALID` — товарный состав слишком маленький для то… |
| errors[].items_validation | array<ErrorItemsValidation> |  | Ошибки валидации. |
| errors[].items_validation | array<ErrorItemsValidation> |  | Ошибки валидации. |
| errors[].macrolocal_cluster_ids | array<string> |  | Идентификаторы кластеров размещения. |
| errors[].message | string |  | Сообщение об ошибке. |
| errors[].skus | array<string> |  | Список идентификаторов товаров — SKU. |
| status | object (v2DraftCreateInfoResponseStatusEnum) |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
