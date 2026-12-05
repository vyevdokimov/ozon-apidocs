---
spec: seller
path: /v2/product/pictures/info
method: POST
operation_id: ProductAPI_ProductInfoPicturesV2
tags: [ProductAPI]
deprecated: false
---

# POST /v2/product/pictures/info

**operationId:** `ProductAPI_ProductInfoPicturesV2`  
**Теги:** ProductAPI  
**Статус:** актуален

**Получить изображения товаров**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2ProductInfoPicturesRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| product_id | array<string> | да | Список идентификаторов товаров в системе Ozon — `product_id`. |

## Ответы

### 200 — Изображения товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<v2ProductInfoPicturesResponseItem> |  | Изображения товаров. |
| items[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| items[].primary_photo | array<string> |  | Ссылка на главное изображение. |
| items[].photo | array<string> |  | Ссылки на фотографии товара. |
| items[].color_photo | array<string> |  | Ссылки на загруженные образцы цвета. |
| items[].errors | array<v2ProductInfoPicturesResponseError> |  | Список ошибок по изображениям товара. |
| items[].errors | array<v2ProductInfoPicturesResponseError> |  | Список ошибок по изображениям товара. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
