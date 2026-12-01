---
spec: seller
path: /v2/posting/fbs/product/country/set
method: POST
operation_id: PostingAPI_SetCountryProductFbsPostingV2
tags: [FBS]
deprecated: false
---

# POST /v2/posting/fbs/product/country/set

**operationId:** `PostingAPI_SetCountryProductFbsPostingV2`  
**Теги:** FBS  
**Статус:** актуален

**Добавить информацию о стране-изготовителе товара**

Метод для добавления на продукт атрибута «Страна-изготовитель», если он не был указан.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v2FbsPostingProductCountrySetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления. |
| product_id | integer (int64) | да | Идентификатор товара в системе Ozon — `product_id`. |
| country_iso_code | string | да | Двухбуквенный код добавляемой страны по стандарту ISO_3166-1. Список доступных стран-изготовителей и их ISO коды можно получить с помощью метода [/v2/posting/fbs/product/country/list](#operation/PostingAPI_ListCountryProductFbsPostingV2). |

## Ответы

### 200 — Страна-изготовитель добавлена

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| is_gtd_needed | boolean |  | Признак того, что необходимо передать номер грузовой таможенной декларации (ГТД) для продукта и отправления. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
