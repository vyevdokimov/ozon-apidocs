---
spec: seller
path: /v1/description-category/tree
method: POST
operation_id: DescriptionCategoryAPI_GetTree
tags: [CategoryAPI]
deprecated: false
---

# POST /v1/description-category/tree

**operationId:** `DescriptionCategoryAPI_GetTree`  
**Теги:** CategoryAPI  
**Статус:** актуален

**Дерево категорий и типов товаров**

Возвращает категории и типы для товаров в виде дерева. Создание товаров доступно только в категориях последнего уровня, сравните именно их с категориями на своей площадке. Категории не создаются по запросу пользователя. Внимательно выбирайте категорию для товара: для разных категорий применяется разный размер комиссии.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetTreeRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| language | object (languageLanguage) |  |  |

## Ответы

### 200 — Дерево категорий

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<v1GetTreeResponseItem> |  | Список категорий. |
| result[].description_category_id | integer (int64) |  | Идентификатор категории. |
| result[].category_name | string |  | Название категории. |
| result[].children | array<v1GetTreeResponseItem> |  | Дерево подкатегорий. |
| result[].children | array<v1GetTreeResponseItem> |  | Дерево подкатегорий. |
| result[].disabled | boolean |  | `true`, если в категории нельзя создавать товары. `false`, если можно. |
| result[].type_id | integer (int64) |  | Идентификатор типа товара. |
| result[].type_name | string |  | Название типа товара. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
