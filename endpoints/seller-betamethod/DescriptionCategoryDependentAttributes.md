---
spec: seller
path: /v1/description-category/dependent-attributes
method: POST
operation_id: DescriptionCategoryDependentAttributes
tags: [BetaMethod]
deprecated: false
---

# POST /v1/description-category/dependent-attributes

**operationId:** `DescriptionCategoryDependentAttributes`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить зависимые характеристики**

Возвращает пары идентификаторов родительской и дочерней характеристик. Получите возможные значения дочерней характеристики для значений родительской методом [/v1/description-category/dependent-attributes/values](#operation/DescriptionCategoryDependentAttributesValues). Характеристика с `parent_attribute_id = 8229` — это идентификатор типа товара `type_id`. Не указывайте её в параметре `items.attributes.id` в запросах к методам [/v3/product/import](#operation/ProductAPI_ImportProductsV3) и [/v1/product/attributes/update](#operation/ProductAPI_ProductUpdateAttributes). Вы можете оставить обратн…

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `category.description.v1.DescriptionCategoryDependentAttributesRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| description_category_id | integer (int64) | да | Идентификатор категории из метода [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |
| type_id | integer (int64) |  | Идентификатор типа товара из метода [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |

## Ответы

### 200 — Зависимые характеристики

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<category.description.v1.DescriptionCategoryDependentAttributesResponse.DependentAttributes> |  | Информация о зависимых характеристиках. |
| result[].child_attribute_id | integer (int64) |  | Идентификатор дочерней характеристики. |
| result[].parent_attribute_id | integer (int64) |  | Идентификатор родительской характеристики. |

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
