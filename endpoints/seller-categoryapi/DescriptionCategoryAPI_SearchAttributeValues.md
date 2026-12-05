---
spec: seller
path: /v1/description-category/attribute/values/search
method: POST
operation_id: DescriptionCategoryAPI_SearchAttributeValues
tags: [CategoryAPI]
deprecated: false
---

# POST /v1/description-category/attribute/values/search

**operationId:** `DescriptionCategoryAPI_SearchAttributeValues`  
**Теги:** CategoryAPI  
**Статус:** актуален

**Поиск по справочным значениям характеристики**

Возвращает справочные значения характеристики по заданному значению `value` в запросе. Узнать, есть ли вложенный справочник, можно через метод [/v1/description-category/attribute](#operation/DescriptionCategoryAPI_GetAttributes).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SearchAttributeValuesRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| attribute_id | integer (int64) | да | Идентификатор характеристики. Можно получить с помощью метода [/v1/description-category/attribute](#operation/DescriptionCategoryAPI_GetAttributes). |
| description_category_id | integer (int64) | да | Идентификатор категории. Можно получить с помощью метода [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |
| limit | integer (int64) | да | Количество значений в ответе: - максимум — 100, - минимум — 1. |
| type_id | integer (int64) | да | Идентификатор типа товара. Можно получить с помощью метода [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |
| value | string | да | Значение, по которому система будет искать справочные значения. Минимум — 2 символа. |

## Ответы

### 200 — Справочные значения характеристики.

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<SearchAttributeValuesResponseValue> |  | Значения характеристики. |
| result[].id | integer (int64) |  | Идентификатор значения характеристики. |
| result[].info | string |  | Дополнительная информация. |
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
