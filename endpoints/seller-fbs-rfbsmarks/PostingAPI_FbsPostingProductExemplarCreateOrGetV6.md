---
spec: seller
path: /v6/fbs/posting/product/exemplar/create-or-get
method: POST
operation_id: PostingAPI_FbsPostingProductExemplarCreateOrGetV6
tags: [FBS&rFBSMarks]
deprecated: false
---

# POST /v6/fbs/posting/product/exemplar/create-or-get

**operationId:** `PostingAPI_FbsPostingProductExemplarCreateOrGetV6`  
**Теги:** FBS&rFBSMarks  
**Статус:** актуален

**Получить данные созданных экземпляров**

Метод для получения информации по экземплярам товаров из отправления, переданных в методе [/v6/fbs/posting/product/exemplar/set](#operation/PostingAPI_FbsPostingProductExemplarSetV6). Используйте метод для получения `exemplar_id`.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v6FbsPostingProductExemplarCreateOrGetV6Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления. |

## Ответы

### 200 — Данные экземпляров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| multi_box_qty | integer (int32) |  | Количество коробок, в которые упакован товар. |
| posting_number | string |  | Номер отправления. |
| products | array<FbsPostingProductExemplarCreateOrGetV6ResponseProduct> |  | Список товаров. |
| products[].exemplars | array<ProductExemplar> |  | Информация об экземплярах. |
| products[].exemplars | array<ProductExemplar> |  | Информация об экземплярах. |
| products[].has_imei | boolean |  | Признак наличия IMEI. Если IMEI есть — `true`. |
| products[].is_gtd_needed | boolean |  | Признак того, что необходимо передать номер грузовой таможенной декларации (ГТД) для продукта и отправления. |
| products[].is_jw_uin_needed | boolean |  | Признак того, что необходимо передать уникальный идентификационный номер ювелирного изделия (УИН). |
| products[].is_mandatory_mark_needed | boolean |  | Признак того, что необходимо передать маркировку «Честный ЗНАК». |
| products[].is_mandatory_mark_possible | boolean |  | Признак того, что возможно заполнить маркировку «Честный ЗНАК». |
| products[].is_rnpt_needed | boolean |  | Признак того, что необходимо передать номер партии товара (РНПТ). |
| products[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| products[].quantity | integer (int32) |  | Количество экземпляров. |
| products[].sealing_allowed | boolean |  | `true`, если товар можно опломбировать. |
| products[].is_weight_needed | boolean |  | `true`, если товар весовой. |
| products[].weight_max | number (float) |  | Максимальный вес экземпляра. |
| products[].weight_min | number (float) |  | Минимальный вес экземпляра. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
