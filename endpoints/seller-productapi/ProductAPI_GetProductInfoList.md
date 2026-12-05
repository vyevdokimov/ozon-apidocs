---
spec: seller
path: /v3/product/info/list
method: POST
operation_id: ProductAPI_GetProductInfoList
tags: [ProductAPI]
deprecated: false
---

# POST /v3/product/info/list

**operationId:** `ProductAPI_GetProductInfoList`  
**Теги:** ProductAPI  
**Статус:** актуален

**Получить информацию о товарах по идентификаторам**

Метод для получения информации о товарах по их идентификаторам. В теле запроса должен быть массив однотипных идентификаторов, в ответе будет массив `items`. В одном запросе вы можете передать не больше 1000 товаров по параметрам `offer_id`, `product_id` и `sku` в сумме.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v3GetProductInfoListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| offer_id | array<string> |  | Идентификатор товара в системе продавца — артикул. |
| product_id | array<string> |  | Идентификатор товара в системе Ozon — `product_id`. |
| sku | array<string> |  | Идентификатор товара в системе Ozon — SKU. |

## Ответы

### 200 — Список товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<v3GetProductInfoListResponseItem> |  | Массив данных. |
| items[].availabilities | array<GetProductInfoListResponseAvailability> |  | Информация о доступности товара. |
| items[].availabilities | array<GetProductInfoListResponseAvailability> |  | Информация о доступности товара. |
| items[].barcodes | array<string> |  | Все штрихкоды товара. |
| items[].color_image | array<string> |  | Изображение цвета товара. |
| items[].commissions | array<GetProductInfoListResponseCommission> |  | Информация о комиссиях. |
| items[].commissions | array<GetProductInfoListResponseCommission> |  | Информация о комиссиях. |
| items[].created_at | string (date-time) |  | Дата и время создания товара. |
| items[].currency_code | string |  | Валюта. |
| items[].declared_price.amount | string |  | Сумма. |
| items[].declared_price.currency | string |  | Валюта. |
| items[].description_category_id | integer (int64) |  | Идентификатор категории. Используйте его с методами [/v1/description-category/attribute](#operation/DescriptionCategoryAPI_GetAttributes) и [/v1/description-category/attribute/values](#operation/DescriptionCategoryAPI_GetAttributeValues). |
| items[].discounted_fbo_stocks | integer (int32) |  | Остатки уценённого товара на складе Ozon. |
| items[].errors | array<GetProductInfoListResponseError> |  | Информация об ошибках при создании или валидации товара. |
| items[].errors | array<GetProductInfoListResponseError> |  | Информация об ошибках при создании или валидации товара. |
| items[].has_discounted_fbo_item | boolean |  | Признак, что у товара есть уценённые аналоги на складе Ozon. |
| items[].id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| items[].images | array<string> |  | Массив ссылок на изображения. Изображения в массиве расположены в порядке их расположения на сайте. Если параметр `primary_image` не указан, первое изображение в массиве главное для товара. |
| items[].is_archived | boolean |  | `true`, если товар архивирован вручную. |
| items[].is_autoarchived | boolean |  | `true`, если товар архивирован автоматически. |
| items[].is_discounted | boolean |  | Признак, является ли товар уценённым: - Если товар создавался продавцом как уценённый — `true`. - Если товар не уценённый или был уценён Ozon — `false`. |
| items[].is_kgt | boolean |  | `true`, если товар крупногабаритный. Только для схемы FBS. |
| items[].is_prepayment_allowed | boolean |  | `true`, если возможна предоплата. |
| items[].is_super | boolean |  | Признак супер-товара. [Подробнее о супер-товарах в Базе знаний продавца](https://seller-edu.ozon.ru/fbo/rabota-so-stokom/super-tovary) |
| items[].min_price | string |  | Нижний порог предельной цены товара. Действует при автоприменении акций, автодобавлении товара в акции и в стратегиях ценообразования. Покупатели не видят это значение. |
| items[].model_info.count | integer (int64) |  | Количество товаров в ответе. |
| items[].model_info.model_id | integer (int64) |  | Идентификатор модели товара. |
| items[].name | string |  | Название. |
| items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| items[].old_price | string |  | Цена, которую покупатели видят зачёркнутой. |
| items[].price | string |  | Предельная цена товара без акций. Выше этого значения цену для покупателя не поднимем. |
| items[].price_indexes.color_index | object (PriceIndexesColorIndex) |  |  |
| items[].price_indexes.external_index_data | object (PriceIndexesIndexDataExternal) |  |  |
| items[].price_indexes.ozon_index_data | object (PriceIndexesIndexDataOzon) |  |  |
| items[].price_indexes.self_marketplaces_index_data | object (PriceIndexesIndexDataSelf) |  |  |
| items[].primary_image | array<string> |  | Главное изображение товара. |
| items[].promotions | array<v3GetProductInfoListResponsePromotion> |  | Акции. |
| items[].promotions | array<v3GetProductInfoListResponsePromotion> |  | Акции. |
| items[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| items[].sources | array<GetProductInfoListResponseSource> |  | Информация об источниках создания товара. С 1 июля 2023 года продавцы создают товары по схеме SDS. |
| items[].sources | array<GetProductInfoListResponseSource> |  | Информация об источниках создания товара. С 1 июля 2023 года продавцы создают товары по схеме SDS. |
| items[].statuses.is_created | boolean |  | `true`, если товар создан корректно. |
| items[].statuses.moderate_status | string |  | Статус модерации. |
| items[].statuses.status | string |  | Статус товара. |
| items[].statuses.status_description | string |  | Описание статуса товара. |
| items[].statuses.status_failed | string |  | Статус товара, в котором возникла ошибка. |
| items[].statuses.status_name | string |  | Название статуса товара. |
| items[].statuses.status_tooltip | string |  | Описание статуса. |
| items[].statuses.status_updated_at | string (date-time) |  | Время последнего изменения статуса. |
| items[].statuses.validation_status | string |  | Статус валидации. |
| items[].stocks.has_stock | boolean |  | `true`, если есть остаток на складах. |
| items[].stocks.stocks | array<GetProductInfoListResponseStocksStock> |  | Статус остатков товара. |
| items[].type_id | integer (int64) |  | Идентификатор типа товара. |
| items[].updated_at | string (date-time) |  | Дата последнего обновления товара. |
| items[].vat | string |  | Ставка НДС для товара. |
| items[].visibility_details.has_price | boolean |  | Если установлена цена — `true`. |
| items[].visibility_details.has_stock | boolean |  | Если есть остаток на складах — `true`. |
| items[].volume_weight | number (double) |  | Объёмный вес товара. |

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
