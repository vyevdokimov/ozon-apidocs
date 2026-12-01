---
spec: seller
path: /v1/product/visibility/set
method: POST
operation_id: ProductVisibilitySet
tags: [BetaMethod]
deprecated: false
---

# POST /v1/product/visibility/set

**operationId:** `ProductVisibilitySet`  
**Теги:** BetaMethod  
**Статус:** актуален

**Настроить видимость товара на витрине Ozon и Ozon Селект**

Метод доступен продавцам, которые подключены к Ozon Селект или Ozon Доставке. Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1951-Novyi-metod-upravleniia-vidimostiu-na-vitrinakh/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `product.v1.ProductVisibilitySetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| item_placement | array<product.v1.ProductVisibilitySetRequest.ItemPlacement> | да | Информация о видимости товара. |
| item_placement[].placement | object (product.v1.ProductVisibilitySetRequest.ItemPlacement.Placement.Enum) | да |  |
| item_placement[].sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |

## Ответы

### 200 — Видимость товара настроена

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<product.v1.ProductVisibilitySetResponse.Items> |  | Информация о видимости товаров. |
| items[].select_permission | object (product.v1.ProductVisibilitySetResponse.Items.SelectPermission.Enum) |  |  |
| items[].seller_item_placement | object (product.v1.ProductVisibilitySetResponse.Items.SellerItemPlacement.Enum) |  |  |
| items[].seller_item_placement_list | array<product.v1.ProductVisibilitySetResponse.Items.SellerItemPlacementList.Enum> |  | Список значений видимости, которые установил продавец: - `UNSPECIFIED` — не определено; - `OZON` — только на Ozon; - `SELECT` — только на Селект. |
| items[].seller_item_placement_list | array<product.v1.ProductVisibilitySetResponse.Items.SellerItemPlacementList.Enum> |  | Список значений видимости, которые установил продавец: - `UNSPECIFIED` — не определено; - `OZON` — только на Ozon; - `SELECT` — только на Селект. |
| items[].showcases_visibility | object (product.v1.ProductVisibilitySetResponse.Items.ShowcasesVisibility.Enum) |  |  |
| items[].showcases_visibility_list | array<product.v1.ProductVisibilitySetResponse.Items.ShowcasesVisibilityList.Enum> |  | Список витрин, на которых показывается товар: - `UNSPECIFIED` — не определено; - `OZON` — только на Ozon; - `SELECT` — только на Селект. |
| items[].showcases_visibility_list | array<product.v1.ProductVisibilitySetResponse.Items.ShowcasesVisibilityList.Enum> |  | Список витрин, на которых показывается товар: - `UNSPECIFIED` — не определено; - `OZON` — только на Ozon; - `SELECT` — только на Селект. |
| items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| items[].warnings | array<string> |  | Предупреждения. |
| items_errors | array<product.v1.ProductVisibilitySetResponse.ItemsErrors> |  | Товары с ошибками. |
| items_errors[].code | string |  | Код ошибки. |
| items_errors[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
