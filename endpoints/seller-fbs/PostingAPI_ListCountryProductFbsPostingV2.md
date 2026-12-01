---
spec: seller
path: /v2/posting/fbs/product/country/list
method: POST
operation_id: PostingAPI_ListCountryProductFbsPostingV2
tags: [FBS]
deprecated: false
---

# POST /v2/posting/fbs/product/country/list

**operationId:** `PostingAPI_ListCountryProductFbsPostingV2`  
**Теги:** FBS  
**Статус:** актуален

**Список доступных стран-изготовителей**

Метод для получения списка доступных стран-изготовителей и их ISO кодов.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v2FbsPostingProductCountryListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| name_search | string |  | Фильтрация по строке. |

## Ответы

### 200 — Список доступных стран-изготовителей

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<v2FbsPostingProductCountryListResponseResult> |  | Список стран-изготовителей и ISO коды. |
| result[].name | string |  | Название страны на русском языке. |
| result[].country_iso_code | string |  | ISO код страны. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
