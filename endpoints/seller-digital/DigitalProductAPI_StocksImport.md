---
spec: seller
path: /v1/product/digital/stocks/import
method: POST
operation_id: DigitalProductAPI_StocksImport
tags: [Digital]
deprecated: false
---

# POST /v1/product/digital/stocks/import

**operationId:** `DigitalProductAPI_StocksImport`  
**Теги:** Digital  
**Статус:** актуален

**Обновить количество цифровых товаров**

Метод доступен только продавцам, работающим с цифровыми товарами. Используйте метод, чтобы изменить информацию о количестве товара в наличии.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1StocksImportRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| stocks | array<StocksImportRequestItemStock> |  | Данные об остатках. |
| stocks[].offer_id | string | да | Идентификатор товара в системе продавца — артикул. |
| stocks[].stock | integer (int64) | да | Количество товара в наличии. |

## Ответы

### 200 — Количество товаров обновлено

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| status | array<StocksImportResponseItemStatus> |  | Информация о товарах. |
| status[].errors | array<ItemStatusError> |  | Ошибки, которые возникли при обработке запроса. |
| status[].errors | array<ItemStatusError> |  | Ошибки, которые возникли при обработке запроса. |
| status[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| status[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| status[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| status[].updated | boolean |  | `true`, если запрос выполнен успешно и остатки обновлены. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
