---
spec: seller
path: /v4/product/info/attributes
method: POST
operation_id: ProductAPI_GetProductAttributesV4
tags: [ProductAPI]
deprecated: false
---

# POST /v4/product/info/attributes

**operationId:** `ProductAPI_GetProductAttributesV4`  
**Теги:** ProductAPI  
**Статус:** актуален

**Получить описание характеристик товара**

Возвращает описание характеристик товаров по идентификатору и видимости. Товар можно искать по `offer_id`, `product_id` или `sku`.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `productv4GetProductAttributesV4Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.offer_id | array<string> |  | Фильтр по параметру `offer_id`. Можно передавать список значений. |
| filter.product_id | array<string> |  | Фильтр по параметру `product_id`. Можно передавать до 1000 значений. |
| filter.sku | array<string> |  | Идентификатор товара в системе Ozon — SKU. |
| filter.visibility | object (productv2GetProductListRequestFilterFilterVisibility) |  |  |
| last_id | string |  | Идентификатор последнего значения на странице. Оставьте это поле пустым при выполнении первого запроса. Чтобы получить следующие значения, укажите `last_id` из ответа предыдущего запроса. |
| limit | integer (int32) |  | Количество значений на странице. |
| sort_by | string |  | Параметр, по которому товары будут отсортированы: - `sku` — сортировка по идентификатору товара в системе Ozon; - `offer_id` — сортировка по артикулу товара; - `id` — сортировка по идентификатору товара; - `title` — сортировка по названию товара. |
| sort_dir | string |  | Направление сортировки: - `asc` — по возрастанию, - `desc` — по убыванию. |

## Ответы

### 200 — Описание характеристик товара

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<productv4GetProductAttributesV4ResponseResult> |  | Результаты запроса. |
| result[].attributes | array<productGetProductAttributesV4ResponseAttribute> |  | Список характеристик товара. |
| result[].attributes | array<productGetProductAttributesV4ResponseAttribute> |  | Список характеристик товара. |
| result[].attributes_with_defaults | array<integer> |  | Список идентификаторов характеристик со значением по умолчанию. |
| result[].barcode | string |  | Штрихкод. |
| result[].barcodes | array of strings |  | Все штрихкоды товара. |
| result[].description_category_id | integer (int64) |  | Идентификатор категории. Используйте его с методами [/v1/description-category/attribute](#operation/DescriptionCategoryAPI_GetAttributes) и [/v1/description-category/attribute/values](#operation/DescriptionCategoryAPI_GetAttributeValues). |
| result[].color_image | string |  | Маркетинговый цвет. |
| result[].complex_attributes | array<GetProductAttributesV4ResponseAttribute> |  | Массив вложенных характеристик. |
| result[].complex_attributes | array<GetProductAttributesV4ResponseAttribute> |  | Массив вложенных характеристик. |
| result[].depth | integer (int64) |  | Глубина. |
| result[].dimension_unit | string |  | Единица измерения габаритов: - `mm` — миллиметры, - `cm` — сантиметры, - `in` — дюймы. |
| result[].height | integer (int64) |  | Высота упаковки. |
| result[].id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| result[].images | array of strings |  | Массив ссылок на изображения товара. Порядок изображений аналогичен порядку в карточке товаров. |
| result[].model_info.model_id | integer (int64) |  | Идентификатор модели. |
| result[].model_info.count | integer (int64) |  | Количество объединённых товаров модели. |
| result[].name | string |  | Название товара. |
| result[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| result[].pdf_list | array<v4GetProductAttributesResponsePdf> |  | Массив PDF-файлов. |
| result[].pdf_list | array<v4GetProductAttributesResponsePdf> |  | Массив PDF-файлов. |
| result[].primary_image | string |  | Ссылка на главное изображение товара. |
| result[].sku | string |  | Идентификатор товара в системе Ozon — SKU. |
| result[].type_id | integer (int64) |  | Идентификатор типа товара. |
| result[].weight | integer (int64) |  | Вес товара в упаковке. |
| result[].weight_unit | string |  | Единица измерения веса. |
| result[].width | integer (int64) |  | Ширина упаковки. |
| last_id | string |  | Идентификатор последнего значения на странице. Чтобы получить следующие значения, укажите полученное значение в следующем запросе в параметре `last_id`. |
| total | string (int64) |  | Количество товаров в списке. |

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
