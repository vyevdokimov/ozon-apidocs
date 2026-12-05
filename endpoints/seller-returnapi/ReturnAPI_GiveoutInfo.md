---
spec: seller
path: /v1/return/giveout/info
method: POST
operation_id: ReturnAPI_GiveoutInfo
tags: [ReturnAPI]
deprecated: false
---

# POST /v1/return/giveout/info

**operationId:** `ReturnAPI_GiveoutInfo`  
**Теги:** ReturnAPI  
**Статус:** актуален

**Информация о возвратной отгрузке**

Метод для получения информации о возвратной отгрузке. В параметр `giveout_id` передаётся значение, полученное в методе [/v1/return/giveout/list](#operation/ReturnAPI_GiveoutList).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GiveoutInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| giveout_id | integer (int64) | да | Идентификатор отгрузки. |

## Ответы

### 200 — Информация о возвратной отгрузке

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| articles | array<GiveoutInfoResponseArticleDetails> |  | Артикулы товаров. |
| articles[].approved | boolean |  | `true`, если отгрузка подтверждена. |
| articles[].barcodes | array<return.v1.GiveoutInfoResponse.ArticleDetails.Barcode> |  | Штрихкоды товара. |
| articles[].barcodes | array<return.v1.GiveoutInfoResponse.ArticleDetails.Barcode> |  | Штрихкоды товара. |
| articles[].delivery_schema | object (v1GiveoutDeliverySchema) |  |  |
| articles[].name | string |  | Название товара. |
| articles[].seller_id | integer (int64) |  | Идентификатор продавца. |
| articles[].type | object (return.v1.GiveoutInfoResponse.ArticleDetails.Type.Enum) |  |  |
| giveout_id | integer (int64) |  | Идентификатор отгрузки. |
| giveout_status | object (v1GiveoutStatus) |  |  |
| warehouse_address | string |  | Адрес склада. |
| warehouse_name | string |  | Название склада. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
