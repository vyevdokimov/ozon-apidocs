---
spec: seller
path: /v1/return/box/get-by-barcode
method: POST
operation_id: ReturnAPI_BoxGetByBarcode
tags: [BetaMethod]
deprecated: false
---

# POST /v1/return/box/get-by-barcode

**operationId:** `ReturnAPI_BoxGetByBarcode`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить информацию о возвратных коробках по штрихкоду с этикетки**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2177-Novyi-metod-dlia-polucheniia-ostatkov-FBO/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `return.v1.BoxGetByBarcodeRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| barcode | integer (int64) | да | Штрихкод с возвратной этикетки — `lozon_id`. |

## Ответы

### 200 — Информация о возвратных коробках

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| box_barcode | string |  | Штрихкод коробки. |
| box_id | integer (int64) |  | Идентификатор коробки. |
| cargo_box_id | string |  | Идентификатор груза. |
| destination_warehouse.id | integer (int64) |  | Идентификатор склада. |
| destination_warehouse.name | string |  | Название склада. |
| destination_warehouse.type | object (return.v1.BoxGetByBarcodeResponse.DestinationWarehouse.Type.Enum) |  |  |
| dimensions.height | integer (int32) |  | Высота. |
| dimensions.length | integer (int32) |  | Длина. |
| dimensions.width | integer (int32) |  | Ширина. |
| label_barcode | integer (int64) |  | Штрихкод этикетки возврата. Если `0`, получить штрихкод не удалось. |
| return_type | object (return.v1.BoxGetByBarcodeResponse.ReturnType.Enum) |  |  |
| state | object (return.v1.BoxGetByBarcodeResponse.State.Enum) |  |  |
| supply_id | integer (int64) |  | Идентификатор поставки. |
| type | object (return.v1.BoxGetByBarcodeResponse.Type.Enum) |  |  |
| updated_at | string (date-time) |  | Дата последнего обновления. |
| utilization_reason | object (return.v1.BoxGetByBarcodeResponse.UtilizationReason.Enum) |  |  |
| volume_in_litres | number (double) |  | Объём коробки в литрах. |
| warehouse.id | integer (int64) |  | Идентификатор склада. |
| warehouse.name | string |  | Название склада. |
| weight | integer (int32) |  | Вес коробки в граммах. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
