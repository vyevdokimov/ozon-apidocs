---
spec: seller
path: /v1/seller-actions/products/add
method: POST
operation_id: SellerActionsProductsAdd
tags: [SellerActions]
deprecated: false
---

# POST /v1/seller-actions/products/add

**operationId:** `SellerActionsProductsAdd`  
**Теги:** SellerActions  
**Статус:** актуален

**Добавить товары в акцию**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1872-Novye-metody-dlia-raboty-s-aktsiiami-sellera) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SellerActionsProductsAddRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | integer (uint64) | да | Идентификатор акции. Получите значение параметра методом [/v1/seller-actions/list](#operation/SellerActionsList). |
| products | array<v1SellerActionsProductsAddRequestProduct> | да | Информация о товарах. |
| products[].action_price | number (double) |  | Цена товара по акции. Если передаёте нецелое число, цена округлится в большую сторону. |
| products[].currency | object (ProductCurrencyEnum) |  |  |
| products[].discount_percent | number (double) |  | Размер скидки в процентах. Передайте параметр, если выбрали механику акции «Скидка» или «Скидка по промокоду» и получили `actions.action_parameters.discount_type = PERCENT` в методе [/v1/seller-actions/list](#operation/SellerActionsList). |
| products[].sku | integer (uint64) | да | Идентификатор товара в системе Ozon — SKU. |

## Ответы

### 200 — Товары добавлены


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
