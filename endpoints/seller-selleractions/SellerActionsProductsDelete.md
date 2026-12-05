---
spec: seller
path: /v1/seller-actions/products/delete
method: POST
operation_id: SellerActionsProductsDelete
tags: [SellerActions]
deprecated: false
---

# POST /v1/seller-actions/products/delete

**operationId:** `SellerActionsProductsDelete`  
**Теги:** SellerActions  
**Статус:** актуален

**Удалить товары из акции**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1872-Novye-metody-dlia-raboty-s-aktsiiami-sellera) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SellerActionsProductsDeleteRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | integer (uint64) | да | Идентификатор акции. Получите значение параметра методом [/v1/seller-actions/list](#operation/SellerActionsList). |
| skus | array<string> | да | Идентификаторы товаров в системе Ozon — SKU. |

## Ответы

### 200 — Товары удалены


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
