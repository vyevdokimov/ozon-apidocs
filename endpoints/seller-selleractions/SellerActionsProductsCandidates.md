---
spec: seller
path: /v1/seller-actions/products/candidates
method: POST
operation_id: SellerActionsProductsCandidates
tags: [SellerActions]
deprecated: false
---

# POST /v1/seller-actions/products/candidates

**operationId:** `SellerActionsProductsCandidates`  
**Теги:** SellerActions  
**Статус:** актуален

**Получить список доступных для акции товаров**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1872-Novye-metody-dlia-raboty-s-aktsiiami-sellera) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SellerActionsProductsCandidatesRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | integer (uint64) | да | Идентификатор акции. Получите значение параметра методом [/v1/seller-actions/list](#operation/SellerActionsList). |
| cursor | integer (uint64) |  | Указатель для выборки следующих данных. |
| limit | integer (int64) | да | Максимальное количество элементов в ответе. |

## Ответы

### 200 — Список товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | integer (uint64) |  | Указатель для выборки следующих данных. |
| has_next | boolean |  | Признак, что в ответе вернулась только часть значений: - `true` — сделайте повторный запрос с новым параметром `cursor` для получения остальных значений; - `false` — ответ содержит все значения. |
| products | array<v1SellerActionsProductsCandidatesResponseProduct> |  | Информация о товарах. |
| products[].action_price | number (double) |  | Цена товара с учётом акции. |
| products[].base_price | number (double) |  | Базовая цена, по которой товар продаётся на Ozon, если не участвует в акции. |
| products[].currency | string |  | Валюта. |
| products[].discount_percent | number (double) |  | Процент скидки. |
| products[].is_active | boolean |  | `true`, если товар участвует в акции. |
| products[].min_seller_price | number (double) |  | Минимальная цена для автоматического добавления товара в акцию. |
| products[].name | string |  | Название товара. |
| products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| products[].price | number (double) |  | Цена товара для покупателя. |
| products[].product_id | integer (uint64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| products[].quant_size | integer (uint64) |  | Размер кванта. |
| products[].quant_type | object (v1SellerActionsProductsCandidatesResponseProductQuantTypeEnum) |  |  |
| products[].sku | array<string> |  | Идентификатор товара в системе Ozon — SKU. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
