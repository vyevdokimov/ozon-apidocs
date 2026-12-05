---
spec: seller
path: /v1/analytics/local-sale/clusters-items/info
method: POST
operation_id: AnalyticsLocalSaleClustersItemsInfo
tags: [BetaMethod]
deprecated: false
---

# POST /v1/analytics/local-sale/clusters-items/info

**operationId:** `AnalyticsLocalSaleClustersItemsInfo`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить информацию о локальности продаж по кластерам**

Метод соответствует разделу [**Аналитика → Планирование поставок → Локальность продаж**](https://seller.ozon.ru/app/analytics/sales-geography/local-packaging). Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2335-Novye-beta-metody-dlia-polucheniia-lokalnosti-prodazh/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `analytics.v1.AnalyticsLocalSaleClustersItemsInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.delivery_schema | object (analytics.v1.AnalyticsLocalSaleClustersItemsInfoRequest.Filter.DeliverySchema.Enum) |  |  |
| filter.description_categories | array<analytics.v1.AnalyticsLocalSaleClustersItemsInfoRequest.Filter.DescriptionCategory> |  | Категория товара. |
| filter.description_categories[].category_id | integer (int64) | да | Идентификатор родительской категории. Получите методом [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |
| filter.description_categories[].children_category_id | integer (int64) |  | Идентификатор дочерней категории. Получите методом [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |
| filter.description_categories[].type_id | integer (int64) |  | Идентификатор типа товара. Получите методом [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |
| filter.macrolocal_cluster_from_ids | array<string> |  | Идентификатор кластера отгрузки. Получите методом [/v2/cluster/list](#operation/DraftClusterList). |
| filter.macrolocal_cluster_to_ids | array<string> | да | Идентификатор кластера доставки. Получите методом [/v2/cluster/list](#operation/DraftClusterList). |
| filter.overpayment_reasons | array<analytics.v1.AnalyticsLocalSaleClustersItemsInfoRequest.Filter.OverpaymentReason.Enum> |  | Причина переплаты: - `NO_SUPPLIES_TO_CLUSTER` — не было поставок в кластер; - `MISSING_ITEMS_IN_CLUSTER` — не все товары поставлялись в кластер; - `FREQUENT_OUT_OF_STOCK` — часто заканчиваются товары. |
| filter.overpayment_reasons | array<analytics.v1.AnalyticsLocalSaleClustersItemsInfoRequest.Filter.OverpaymentReason.Enum> |  | Причина переплаты: - `NO_SUPPLIES_TO_CLUSTER` — не было поставок в кластер; - `MISSING_ITEMS_IN_CLUSTER` — не все товары поставлялись в кластер; - `FREQUENT_OUT_OF_STOCK` — часто заканчиваются товары. |
| filter.period.from | string ( YYYY-MM-DD) | да | Начало периода. |
| filter.period.to | string ( YYYY-MM-DD) | да | Конец периода. |
| filter.skus | array<string> |  | Идентификатор товара в системе Ozon — SKU. |
| filter.supply_period | object (analytics.v1.AnalyticsLocalSaleClustersItemsInfoRequest.Filter.SupplyPeriod.Enum) |  |  |
| limit | integer (int64) | да | Количество товаров в ответе. |
| offset | integer (int64) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. |
| sort_by | object (analytics.v1.AnalyticsLocalSaleClustersItemsInfoRequest.SortBy.Enum) |  |  |
| sort_dir | object (analytics.v1.AnalyticsLocalSaleClustersItemsInfoRequest.SortDir.Enum) |  |  |

## Ответы

### 200 — Информация о локальности продаж по кластерам

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<analytics.v1.AnalyticsLocalSaleClustersItemsInfoResponse.Item> |  | Список товаров. |
| items[].cluster_to_id | integer (int64) |  | Идентификатор кластера. |
| items[].item.delivery_schemas | array<analytics.v1.AnalyticsLocalSaleClustersItemsInfoResponse.Item.ItemInfo.DeliverySchema.Enum> |  | Схема продажи: - `FBO`, - `FBS`. |
| items[].item.image | string |  | Ссылка на изображение товара. |
| items[].item.name | string |  | Название товара. |
| items[].item.offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| items[].item.sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| items[].metrics.attention_level | object (analytics.v1.AnalyticsLocalSaleClustersItemsInfoResponse.Item.Metrics.AttentionLevel.Enum) |  |  |
| items[].metrics.impact_share | number (double) |  | Доля влияния на переплату в процентах. |
| items[].metrics.local_data | object (analytics.v1.AnalyticsLocalSaleClustersItemsInfoResponse.Item.Metrics.LocalData) |  |  |
| items[].metrics.overpayment | object (analytics.v1.AnalyticsLocalSaleClustersItemsInfoResponse.Item.Metrics.Overpayment) |  |  |
| items[].metrics.overpayment_reasons | array<analytics.v1.AnalyticsLocalSaleClustersItemsInfoResponse.Item.Metrics.OverpaymentReasonInfo> |  | Причины переплат за логистику. |
| items[].metrics.price | number (double) |  | Стоимость товаров, которые рекомендуются к поставке. |
| items[].metrics.recommended_supply | integer (int32) |  | Рекомендуемое количество товаров к поставке. |
| total | integer (int64) |  | Общее количество товаров. |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
