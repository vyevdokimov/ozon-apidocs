---
spec: seller
path: /v1/product/placement-zone/info
method: POST
operation_id: ProductAPI_GetProductPlacementZoneInfo
tags: [CategoryAPI]
deprecated: false
---

# POST /v1/product/placement-zone/info

**operationId:** `ProductAPI_GetProductPlacementZoneInfo`  
**Теги:** CategoryAPI  
**Статус:** актуален

**Получить зоны размещения товаров по SKU перед поставкой**

Вы можете отправить не больше 10 запросов в секунду. [Подробнее о зонах размещения в Базе знаний продавца](https://seller-edu.ozon.ru/libra/fbo/gruzomesta-i-podgotovka-k-otgruzke/k-kakoi-zone-otnositsya-tovar)

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1GetProductPlacementZoneInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<string> | да | Список идентификаторов товаров в системе Ozon — SKU. |

## Ответы

### 200 — Информация о зонах размещения

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| products_placement | array<GetProductPlacementZoneInfoResponseProductPlacement> |  | Список товаров с их зонами размещения. |
| products_placement[].placement_zone | object (ProductPlacementPlacementZoneEnum) |  |  |
| products_placement[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
