---
spec: seller
path: /v1/description-category/dependent-attributes/values
method: POST
operation_id: DescriptionCategoryDependentAttributesValues
tags: [BetaMethod]
deprecated: false
---

# POST /v1/description-category/dependent-attributes/values

**operationId:** `DescriptionCategoryDependentAttributesValues`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить возможные значения дочерней характеристики**

Возвращает возможные значения дочерней характеристики для значений родительской. Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2296-Novye-metody-zavisimykh-atributov/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `category.description.v1.DescriptionCategoryDependentAttributesValuesRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| child_attribute_id | integer (int64) | да | Идентификатор дочерней характеристики. |
| cursor | string |  | Указатель для выборки следующих данных. |
| description_category_id | integer (int64) |  | Идентификатор категории из метода [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |
| limit | integer (int64) |  | Количество значений в ответе. |
| parent_attribute_id | integer (int64) | да | Идентификатор родительской характеристики. |
| type_id | integer (int64) |  | Идентификатор типа товара из метода [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). |

## Ответы

### 200 — Возможные значения дочерней характеристики

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| result | array<category.description.v1.DescriptionCategoryDependentAttributesValuesResponse.DependentAttributesValuesResult> |  | Информация о зависимых характеристиках. |
| result[].children | array<category.description.v1.DescriptionCategoryDependentAttributesValuesResponse.DependentAttributesValuesResult.ChildrenValue> |  | Информация о дочерних характеристиках. |
| result[].children | array<category.description.v1.DescriptionCategoryDependentAttributesValuesResponse.DependentAttributesValuesResult.ChildrenValue> |  | Информация о дочерних характеристиках. |
| result[].parent_value | string |  | Значение родительской характеристики. |
| result[].parent_value_id | integer (int64) |  | Идентификатор значения родительской характеристики. |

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
