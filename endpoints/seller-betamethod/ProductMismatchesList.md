---
spec: seller
path: /v1/product/mismatches/list
method: POST
operation_id: ProductMismatchesList
tags: [BetaMethod]
deprecated: false
---

# POST /v1/product/mismatches/list

**operationId:** `ProductMismatchesList`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить несоответствия характеристик товаров**

Метод возвращает информацию о несоответствиях характеристик товаров. [Подробнее о несоответствиях в Базе знаний продавца](https://seller-edu.ozon.ru/libra/work-with-goods/zagruzka-tovarov/creating-goods/oshibki-pri-rabote-s-kartochkami#несоответствия-между-полями-карточки) Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2232-Novyi-metod-polucheniia-nesootvetstvii-po-tovaram/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `product.v1.ProductMismatchesListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| skus | array<string> | да | Список идентификаторов товаров в системе Ozon — SKU. |

## Ответы

### 200 — Несоответствия характеристик

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<product.v1.ProductMismatchesListResponse.Result> |  | Информация о несоответствиях товаров. |
| result[].has_mismatches | boolean |  | `true`, если в характеристиках товара есть несоответствия. |
| result[].mismatches | array<product.v1.ProductMismatchesListResponse.Result.Mismatches> |  | Список несоответствий. |
| result[].mismatches | array<product.v1.ProductMismatchesListResponse.Result.Mismatches> |  | Список несоответствий. |
| result[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |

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
