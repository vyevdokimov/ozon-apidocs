---
spec: seller
path: /v1/supply-order/bundle
method: POST
operation_id: SupplyOrderBundle
tags: [FBO]
deprecated: false
---

# POST /v1/supply-order/bundle

**operationId:** `SupplyOrderBundle`  
**Теги:** FBO  
**Статус:** актуален

**Состав поставки или заявки на поставку**

Используйте метод, чтобы получить товарный состав поставки или черновика заявки на поставку. Одним вызовом метода можно получить состав одной поставки или черновика заявки.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1GetSupplyOrderBundleRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| bundle_ids | array<string> | да | Идентификаторы товарного состава поставки. Можно получить в методе [/v3/supply-order/get](#operation/SupplyOrderGet). |
| is_asc | boolean |  | `true`, чтобы сортировать по возрастанию. |
| item_tags_calculation.dropoff_warehouse_id | string | да | Идентификатор склада отгрузки поставки. |
| item_tags_calculation.storage_warehouse_ids | array<string> | да | Список идентификаторов складов поставки, не больше 25 значений. |
| last_id | string |  | Идентификатор последнего значения SKU на странице. |
| limit | integer (int32) | да | Количество товаров на странице. |
| query | string |  | Поисковый запрос, например: по названию, артикулу или SKU. |
| sort_field | object (v1ItemSortField) |  |  |

## Ответы

### 200 — Состав поставки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<v1ItemResponse> |  | Список товаров в заявке на поставку. |
| items[].icon_path | string |  | Ссылка на изображение товара. |
| items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| items[].name | string |  | Название товара. |
| items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| items[].quantity | integer (int32) |  | Количество товара. |
| items[].barcode | string |  | Штрихкод товара. |
| items[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| items[].quant | integer (int32) |  | Количество товаров в одной упаковке. |
| items[].is_quant_editable | boolean |  | `true`, если количество товаров в одной упаковке можно изменить. |
| items[].volume_in_litres | number (double) |  | Объём товара в литрах. |
| items[].total_volume_in_litres | number (double) |  | Объём всех товаров в литрах. |
| items[].contractor_item_code | string |  | Идентификатор товара в системе продавца — артикул. |
| items[].sfbo_attribute | object (v1ItemSfboAttribute) |  |  |
| items[].shipment_type | object (v1BundleItemShipmentType) |  |  |
| items[].tags | array<string> |  | Теги товаров из поставки или заявки на поставку. Возможные значения: - `EVSD_REQUIRED` — товар с сертификацией «Меркурий»; - `MARKING_REQUIRED` — товар с обязательной маркировкой «Честный ЗНАК»; - `MARKING_POSSIBLE` — товар с возможной маркировкой «Честный ЗНАК»; - `JEWELRY` — товар с признаком ювелирного изделия; - `TRACEABLE` — товар с признаком прослеживаемости; - `ETTN_REQUIRED` — товар с признаком прослеживаемости, для которого необходима электронная ТТН; - `UNDEFINED` — неизвестный тег. |
| items[].placement_zone | string |  | Зона размещения товара: - `UNSPECIFIED` — не указана; - `CLOSED_ZONE` — закрытая зона; - `DANGEROUS_GOODS` — товар 2–4 класса опасности; - `PRODUCTS` — продукты; - `SORT` — сортируемый товар; - `NON_SORT` — несортируемый товар; - `OVERSIZE` — крупногабаритный товар; - `JEWELRY` — ювелирные изделия; - `UNRESOLVED` — неизвестная зона. |
| total_count | integer (int32) |  | Количество товаров в заявке. |
| has_next | boolean |  | Признак, что в ответе вернули не все товары: - `true` — сделайте повторный запрос с другим значением `last_id`, чтобы получить остальные значения; - `false` — ответ содержит все значения характеристики. |
| last_id | string |  | Идентификатор последнего значения на странице. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
