---
spec: seller
path: /v1/cluster/list
method: POST
operation_id: SupplyDraftAPI_DraftClusterList
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/cluster/list

**operationId:** `SupplyDraftAPI_DraftClusterList`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Информация о кластерах и их складах**

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1DraftClusterListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cluster_ids | array<string> |  | Идентификаторы кластеров. |
| cluster_type | object (v1ClusterType) | да |  |

## Ответы

### 200 — Информация о кластерах

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| clusters | array<v1DraftClusterListResponseCluster> |  | Кластеры. |
| clusters[].id | integer (int64) |  | Идентификатор кластера. |
| clusters[].logistic_clusters | array<DraftClusterListResponseLogisticCluster> |  | Информация о складах кластера. |
| clusters[].logistic_clusters | array<DraftClusterListResponseLogisticCluster> |  | Информация о складах кластера. |
| clusters[].macrolocal_cluster_id | integer (int64) |  | Идентификатор кластера размещения. |
| clusters[].name | string |  | Название кластера. |
| clusters[].type | string |  | Тип кластера: - `CLUSTER_TYPE_OZON` — кластер в России, - `CLUSTER_TYPE_CIS` — кластер в СНГ. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
