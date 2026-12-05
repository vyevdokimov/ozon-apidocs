---
spec: seller
path: /v1/draft/multi-cluster/create
method: POST
operation_id: DraftMultiClusterCreate
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/draft/multi-cluster/create

**operationId:** `DraftMultiClusterCreate`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Создать черновик заявки на поставку для нескольких кластеров**

Черновик заявки на поставку не отображается в личном кабинете продавца и доступен 30 минут. Вы можете создавать черновики заявки на поставку: - 2 раза в минуту; - 50 раз в час; - 500 раз в день. Если превысите лимит, вернётся ошибка 429.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1DraftMultiClusterCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| clusters_info | array<v1DraftMultiClusterCreateRequestClusterInfo> | да | Информация о кластерах. |
| clusters_info[].items | array<v1DraftMultiClusterCreateRequestClusterInfoItem> | да | Товарный состав заявки на поставку. |
| clusters_info[].items[].quantity | integer (int32) | да | Количество. |
| clusters_info[].items[].sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |
| clusters_info[].macrolocal_cluster_id | integer (int64) | да | Идентификатор кластера размещения. Получите значение параметра методом [/v1/cluster/list](#operation/SupplyDraftAPI_DraftClusterList). |
| deletion_sku_mode | object (v1DraftMultiClusterCreateRequestDeleteSkuModeEnum) | да |  |
| delivery_info.drop_off_warehouse.warehouse_id | integer (int64) | да | Идентификатор склада. |
| delivery_info.drop_off_warehouse.warehouse_type | object (v1DraftMultiClusterCreateRequestDeliveryInfoDropOffWarehouseWarehouseTypeEnum) | да |  |
| delivery_info.seller_warehouse_id | integer (int64) |  | Идентификатор склада продавца. |
| delivery_info.type | object (v1DraftMultiClusterCreateRequestDeliveryInfoTypeEnum) | да |  |

## Ответы

### 200 — Черновик создан

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| draft_id | integer (int64) |  | Идентификатор черновика. Используйте в методе [/v2/draft/create/info](#operation/DraftCreateInfo). |
| errors | array<DraftCreateCommonResponseError> |  | Ошибки. |
| errors[].error_message | object (ErrorErrorMessageEnum) |  |  |
| errors[].error_reasons | array<ErrorErrorReasonEnum> |  | Причина ошибки: - `UNSPECIFIED` — не определена; - `ALL_ITEMS_COUNT_INVALID` — в товарном составе больше 5000 SKU; - `ALL_ITEMS_VOLUME_INVALID` — в товарном составе объём товаров больше 100 000 литров; - `ALL_BUNDLES_EMPTY` — товарные составы пустые; - `HAS_EMPTY_BUNDLE` — минимум 1 товарный состав в черновике пустой; - `DISABLED_FOR_SELLER` — отгрузка курьером отключена для продавца; - `NO_ACTIVE_SELLER_WAREHOUSE` — нет активного склада продавца; - `INVALID_SELLER_WAREHOUSE` — склад продавца недоступен. |
| errors[].error_reasons | array<ErrorErrorReasonEnum> |  | Причина ошибки: - `UNSPECIFIED` — не определена; - `ALL_ITEMS_COUNT_INVALID` — в товарном составе больше 5000 SKU; - `ALL_ITEMS_VOLUME_INVALID` — в товарном составе объём товаров больше 100 000 литров; - `ALL_BUNDLES_EMPTY` — товарные составы пустые; - `HAS_EMPTY_BUNDLE` — минимум 1 товарный состав в черновике пустой; - `DISABLED_FOR_SELLER` — отгрузка курьером отключена для продавца; - `NO_ACTIVE_SELLER_WAREHOUSE` — нет активного склада продавца; - `INVALID_SELLER_WAREHOUSE` — склад продавца недоступен. |
| errors[].items_validation | array<DraftCreateCommonResponseErrorItemsValidation> |  | Ошибки валидации. |
| errors[].items_validation | array<DraftCreateCommonResponseErrorItemsValidation> |  | Ошибки валидации. |
| errors[].macrolocal_cluster_ids | array<string> |  | Список идентификаторов кластера размещения. |
| errors[].message | string |  | Сообщение об ошибке. |
| errors[].skus | array<string> |  | Список идентификаторов товаров — SKU. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
