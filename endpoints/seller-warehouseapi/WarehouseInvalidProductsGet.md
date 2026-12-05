---
spec: seller
path: /v1/warehouse/invalid-products/get
method: POST
operation_id: WarehouseInvalidProductsGet
tags: [WarehouseAPI]
deprecated: false
---

# POST /v1/warehouse/invalid-products/get

**operationId:** `WarehouseInvalidProductsGet`  
**Теги:** WarehouseAPI  
**Статус:** актуален

**Получить список товаров с ограничениями по доставке**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseInvalidProductsGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. При первом запросе оставьте это поле пустым. Чтобы получить следующие значения, укажите `last_id` из ответа предыдущего запроса. |
| warehouse_id | integer (int64) | да | Идентификатор склада. Получите значение параметра методом [/v1/warehouse/warehouses-with-invalid-products](#operation/WarehouseWithInvalidProducts). |

## Ответы

### 200 — Список товаров с ограничениями

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | `true`, если в ответе вернулись не все товары. |
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. Чтобы получить следующие значения, передайте полученное значение в следующем запросе в параметре `last_id`. |
| validation_results | array<WarehouseInvalidProductsGetResponseValidationResult> |  | Результат проверки. |
| validation_results[].item.size | object (ItemSize) |  |  |
| validation_results[].item.sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| validation_results[].item.weight_g | number (double) |  | Вес товара в граммах. |
| validation_results[].state | object (ValidationResultItemStateEnum) |  |  |
| validation_results[].validation_errors | array<ValidationResultValidationError> |  | Информация об ошибках. |
| validation_results[].validation_errors | array<ValidationResultValidationError> |  | Информация об ошибках. |
| warehouse_id | integer (int64) |  | Идентификатор склада. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
