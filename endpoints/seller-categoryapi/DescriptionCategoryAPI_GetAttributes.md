---
spec: seller
path: /v1/description-category/attribute
method: POST
operation_id: DescriptionCategoryAPI_GetAttributes
tags: [CategoryAPI]
deprecated: false
---

# POST /v1/description-category/attribute

**operationId:** `DescriptionCategoryAPI_GetAttributes`  
**Теги:** CategoryAPI  
**Статус:** актуален

**Список характеристик категории**

Получение характеристик для указанных категории и типа товара. Если у `dictionary_id` значение `0`, у атрибута нет вложенных справочников. Если значение другое, то справочники есть. Запросите их методом [/v1/description-category/attribute/values](#operation/DescriptionCategoryAPI_GetAttributeValues).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetAttributesRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| description_category_id | integer (int64) | да | Идентификатор категории. Можно получить с помощью метода [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |
| language | object (languageLanguage) |  |  |
| type_id | integer (int64) | да | Идентификатор типа товара. Можно получить с помощью метода [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |

## Ответы

### 200 — Характеристики категории

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<v1GetAttributesResponseAttribute> |  | Результат запроса. |
| result[].category_dependent | boolean |  | Признак, что значения словарного атрибута зависят от категории: - `true` — у атрибута разные значения для каждой категории. - `false` — у атрибута одинаковые значения для всех категорий. |
| result[].description | string |  | Описание характеристики. |
| result[].dictionary_id | integer (int64) |  | Идентификатор справочника. |
| result[].group_id | integer (int64) |  | Идентификатор группы характеристик. |
| result[].group_name | string |  | Название группы характеристик. |
| result[].id | integer (int64) |  | Идентификатор характеристики. |
| result[].is_aspect | boolean |  | Признак аспектного атрибута. Аспектный атрибут — характеристика, по которой отличаются товары одной модели. Например, у одежды и обуви одной модели могут быть разные расцветки и размеры. То есть цвет и размер — это аспектные атрибуты. Значения поля: - `true` — атрибут аспектный и его нельзя изменить после поставки товара на склад или продажи со своего склада. - `false` — атрибут не аспектный, можно изменить в любое время. |
| result[].is_collection | boolean |  | - `true`, если характеристика — набор значений. - `false`, если характеристика — одно значение. |
| result[].is_required | boolean |  | Признак обязательной характеристики: - `true` — обязательная характеристика, - `false` — характеристику можно не указывать. |
| result[].name | string |  | Название. |
| result[].type | string |  | Тип характеристики. |
| result[].attribute_complex_id | integer (int64) |  | Идентификатор комплексного атрибута. |
| result[].max_value_count | integer (int64) |  | Максимальное количество значений для атрибута. |
| result[].complex_is_collection | boolean |  | Признак, что комплексная характеристика — набор значений: - `true`, если комплексная характеристика — набор значений, - `false`, если комплексная характеристика — одно значение. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
