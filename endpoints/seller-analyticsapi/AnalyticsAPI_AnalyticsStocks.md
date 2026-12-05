---
spec: seller
path: /v1/analytics/stocks
method: POST
operation_id: AnalyticsAPI_AnalyticsStocks
tags: [AnalyticsAPI]
deprecated: false
---

# POST /v1/analytics/stocks

**operationId:** `AnalyticsAPI_AnalyticsStocks`  
**Теги:** AnalyticsAPI  
**Статус:** актуален

**Получить аналитику по остаткам**

Используйте метод, чтобы получить аналитику по остаткам товаров на складах в реальном времени. Метод соответствует разделу [**FBO → Управление остатками**](https://seller.ozon.ru/app/fbo-stocks/stocks-management/) в личном кабинете. В запросе используйте только одно из полей: `cluster_ids` или `macrolocal_cluster_ids`, иначе вернётся ошибка.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1AnalyticsStocksRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cluster_ids | array<string> |  | Фильтр по идентификаторам кластеров. Получить идентификаторы можно через метод [/v1/cluster/list](#operation/SupplyDraftAPI_DraftClusterList). |
| item_tags | array<string> |  | Фильтр по тегам товара: - `ITEM_ATTRIBUTE_NONE` — без тега; - `ECONOM` — эконом-товар; - `NOVEL` — новинка; - `DISCOUNT` — уценённый товар; - `FBS_RETURN` — товар из возврата FBS; - `SUPER` — Super-товар; - `MARKABLE` — товар, подлежащий маркировке. |
| macrolocal_cluster_ids | array<string> |  | Фильтр по идентификаторам макролокальных кластеров. Получить идентификаторы можно в параметре `macrolocal_cluster_ids` метода [/v1/cluster/list](#operation/SupplyDraftAPI_DraftClusterList) или через метод [/v2/cluster/list](#operation/DraftClusterList). |
| placement_zone | array<string> |  | Зона размещения товара: - `PLACEMENT_ZONE_NONE` — не указана; - `CLOSED_ZONE` — закрытая; - `DANGEROUS_GOOD` — опасные товары; - `PRODUCTS_PLUS_17` — продукты; - `SORT` — сортируемый товар; - `NON_SORT_MEZ` — несортируемый товар; - `OVERSIZE` — крупногабаритный товар; - `JEWELRY` — ювелирные изделия; - `UNRESOLVED` — ещё не определена. |
| skus | array<string> | да | Фильтр по идентификаторам товаров в системе Ozon — SKU. |
| turnover_grades | array<string> |  | Фильтр по статусу ликвидности товаров: - `TURNOVER_GRADE_NONE` — нет статуса ликвидности. - `DEFICIT` — дефицитный. Остатков товара хватит до 28 дней. - `POPULAR` — очень популярный. Остатков товара хватит на 28–56 дней. - `ACTUAL` — популярный. Остатков товара хватит на 56–120 дней. - `SURPLUS` — избыточный. Товар продаётся медленно, остатков хватит более чем на 120 дней. - `NO_SALES` — без продаж. У товара нет продаж последние 28 дней. - `WAS_NO_SALES` — был без продаж. У товара не было продаж и остатков последние 28 дней. - `RESTRICTED_NO_SALES` — без продаж, ограничен. У товара не было пр… |
| unmarked_stocks_only | boolean |  | `true`, чтобы получить только товары, которые нужно промаркировать. |
| warehouse_ids | array<string> |  | Фильтр по идентификаторам складов. Получить идентификаторы можно через метод [/v1/warehouse/list](#operation/WarehouseAPI_WarehouseList). |

## Ответы

### 200 — Аналитика по остаткам на складах

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<v1AnalyticsStocksResponseItem> |  | Информация о товарах. |
| items[].ads | number (double) |  | Среднесуточное количество проданных единиц товара за последние 28 дней по всем кластерам. |
| items[].ads_cluster | number (double) |  | Среднесуточное количество проданных единиц товара за последние 28 дней в кластере. |
| items[].available_stock_count | integer (int32) |  | Количество товаров, которые доступны к продаже. Соответствует столбцу «Доступно к продаже». |
| items[].cluster_id | integer (int64) |  | Идентификатор кластера. Получить подробную информацию о кластере можно через метод [/v1/cluster/list](#operation/SupplyDraftAPI_DraftClusterList). |
| items[].cluster_name | string |  | Название кластера. |
| items[].days_without_sales | integer (int32) |  | Количество дней без продаж по всем кластерам. |
| items[].days_without_sales_cluster | integer (int32) |  | Количество дней без продаж в кластере. |
| items[].excess_stock_count | integer (int32) |  | Количество излишков с поставки, которые доступны к вывозу. |
| items[].expiring_stock_count | integer (int32) |  | Количество единиц товара с истекающим сроком годности. |
| items[].idc | number (double) |  | Количество дней, на которое хватит остатка товара с учётом среднесуточных продаж за 28 дней по всем кластерам. |
| items[].idc_cluster | number (double) |  | Количество дней, на которое хватит остатка товара с учётом среднесуточных продаж за 28 дней в кластере. |
| items[].inbound_replenishment | integer (int32) |  | Количество товаров в перемещении. |
| items[].item_tags | array<string> |  | Теги товара: - `UNSPECIFIED` — не определено; - `ITEM_ATTRIBUTE_NONE` — без тега; - `ECONOM` — эконом-товар; - `NOVEL` — новинка; - `DISCOUNT` — уценённый товар; - `FBS_RETURN` — товар из возврата FBS; - `SUPER` — Super-товар; - `MARKABLE` — товар, подлежащий маркировке. |
| items[].macrolocal_cluster_id | integer (int64) |  | Идентификатор макролокального кластера. Получите информацию о кластере методом [/v1/cluster/list](#operation/SupplyDraftAPI_DraftClusterList) или [/v2/cluster/list](#operation/DraftClusterList). |
| items[].name | string |  | Название товара. |
| items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| items[].other_stock_count | integer (int32) |  | Количество единиц товара, проходящих проверку. |
| items[].outbound_pending_delivery | integer (int32) |  | Количество товаров, которые доставляются покупателям. |
| items[].outbound_returns_picking | integer (int32) |  | Количество товаров, которые готовятся к вывозу. |
| items[].outbound_returns_ready_to_ship | integer (int32) |  | Количество товаров, которые готовы к вывозу. |
| items[].outbound_returns_return_to_seller | integer (int32) |  | Количество товаров, которые возвращаются продавцу. |
| items[].placement_zone | array<string> |  | Зона размещения товара: - `UNSPECIFIED` — не указана; - `CLOSED_ZONE` — закрытая; - `DANGEROUS_GOOD` — опасные товары; - `PRODUCTS` — продукты; - `SORT` — сортируемый товар; - `NON_SORT` — несортируемый товар; - `OVERSIZE` — крупногабаритный товар; - `JEWELRY` — ювелирные изделия; - `UNRESOLVED` — ещё не определена. |
| items[].requested_stock_count | integer (int32) |  | Количество единиц товара в заявках на поставку. |
| items[].return_from_customer_stock_count | integer (int32) |  | Количество единиц товара в процессе возврата от покупателей. |
| items[].return_to_seller_stock_count | integer (int32) |  | Количество единиц товара, готовящихся к вывозу по вашей заявке. |
| items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| items[].stock_defect_stock_count | integer (int32) |  | Количество брака, доступное к вывозу со стока. |
| items[].stock_not_being_sold | integer (int32) |  | Количество товаров, которые сняты с продажи. |
| items[].transit_defect_stock_count | integer (int32) |  | Количество брака, доступное к вывозу с поставки. |
| items[].transit_stock_count | integer (int32) |  | Количество единиц товара в поставках в пути. |
| items[].turnover_grade | string |  | Статус ликвидности товара по всем кластерам: - `UNSPECIFIED` — значение не определено. - `TURNOVER_GRADE_NONE` — нет статуса ликвидности. - `DEFICIT` — дефицитный. Остатков товара хватит до 28 дней. - `POPULAR` — очень популярный. Остатков товара хватит на 28–56 дней. - `ACTUAL` — популярный. Остатков товара хватит на 56–120 дней. - `SURPLUS` — избыточный. Товар продаётся медленно, остатков хватит более чем на 120 дней. - `NO_SALES` — без продаж. У товара нет продаж последние 28 дней. - `WAS_NO_SALES` — был без продаж. У товара не было продаж и остатков последние 28 дней. - `RESTRICTED_NO_SAL… |
| items[].turnover_grade_cluster | string |  | Статус ликвидности товара в кластере: - `UNSPECIFIED` — значение не определено. - `TURNOVER_GRADE_NONE` — нет статуса ликвидности. - `DEFICIT` — дефицитный. Остатков товара хватит до 28 дней. - `POPULAR` — очень популярный. Остатков товара хватит на 28–56 дней. - `ACTUAL` — популярный. Остатков товара хватит на 56–120 дней. - `SURPLUS` — избыточный. Товар продаётся медленно, остатков хватит более чем на 120 дней. - `NO_SALES` — без продаж. У товара нет продаж последние 28 дней. - `WAS_NO_SALES` — был без продаж. У товара не было продаж и остатков последние 28 дней. - `RESTRICTED_NO_SALES` — б… |
| items[].valid_stock_count | integer (int32) |  | Количество товаров, которые готовятся к продаже. Соответствует столбцу «Готовим к продаже». |
| items[].waiting_docs_stock_count | integer (int32) |  | Количество маркируемых товаров, которые ожидают ваших действий. |
| items[].waiting_docs_to_export_stock_count | integer (int32) |  | Количество маркируемых товаров, которые ожидают вывоз. |
| items[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| items[].warehouse_name | string |  | Название склада. |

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
