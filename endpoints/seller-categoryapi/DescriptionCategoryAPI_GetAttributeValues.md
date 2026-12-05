---
spec: seller
path: /v1/description-category/attribute/values
method: POST
operation_id: DescriptionCategoryAPI_GetAttributeValues
tags: [CategoryAPI]
deprecated: false
---

# POST /v1/description-category/attribute/values

**operationId:** `DescriptionCategoryAPI_GetAttributeValues`  
**Теги:** CategoryAPI  
**Статус:** актуален

**Справочник значений характеристики**

Возвращает справочник значений характеристики. Узнать, есть ли вложенный справочник, можно через метод [/v1/description-category/attribute](#operation/DescriptionCategoryAPI_GetAttributes).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetAttributeValuesRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| attribute_id | integer (int64) | да | Идентификатор характеристики. Можно получить с помощью метода [/v1/description-category/attribute](#operation/DescriptionCategoryAPI_GetAttributes). |
| description_category_id | integer (int64) | да | Идентификатор категории. Можно получить с помощью метода [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |
| language | object (languageLanguage) |  |  |
| last_value_id | integer (int64) |  | Идентификатор справочника, с которого нужно начать ответ. Если `last_value_id` — 10, то в ответе будут справочники, начиная с одиннадцатого. |
| limit | integer (int64) | да | Количество значений в ответе: - максимум — 2000, - минимум — 1. |
| type_id | integer (int64) | да | Идентификатор типа товара. Можно получить с помощью метода [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |

## Ответы

### 200 — Справочник характеристик

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | Признак, что в ответе вернулась только часть значений характеристики: - `true` — сделайте повторный запрос с новым параметром `last_value_id` для получения остальных значений; - `false` — ответ содержит все значения характеристики. |
| result | array<v1GetAttributeValuesResponseDictionaryValue> |  | Значения характеристики. |
| result[].id | integer (int64) |  | Идентификатор значения характеристики. |
| result[].info | string |  | Дополнительное описание. |
| result[].picture | string |  | Ссылка на изображение. |
| result[].value | string |  | Значение характеристики товара. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
