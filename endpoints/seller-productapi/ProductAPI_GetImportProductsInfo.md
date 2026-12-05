---
spec: seller
path: /v1/product/import/info
method: POST
operation_id: ProductAPI_GetImportProductsInfo
tags: [ProductAPI]
deprecated: false
---

# POST /v1/product/import/info

**operationId:** `ProductAPI_GetImportProductsInfo`  
**Теги:** ProductAPI  
**Статус:** актуален

**Узнать статус добавления или обновления товара**

Позволяет получить статус создания или обновления карточки товара. Если вы обновили изображение или видео по ссылке, но ссылка не изменилась, для изображения или видео в параметре `result.items.status` вернётся `skipped`.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `productGetImportProductsInfoRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| task_id | integer (int64) | да | Код задачи на импорт товаров. Можно получить с помощью метода [/v3/product/import](#operation/ProductAPI_ImportProductsV3). |

## Ответы

### 200 — Статус добавления или обновления товара

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.items | array<GetImportProductsInfoResponseResultItem> |  | Информация о товарах. |
| result.items[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. Максимальная длина строки в значении поля — 50 символов. |
| result.items[].product_id | integer (int64) |  | Идентификатор товара в системе Ozon — `product_id`. |
| result.items[].status | string |  | Статус создания или обновления товара. Информация о товаре обрабатывается очередями. Возможные значения параметра: - `pending` — товар в очереди на обработку; - `imported` — товар успешно загружен; - `failed` — товар загружен с ошибками; - `skipped` — товар не был обновлен, так как запрос не содержал изменений. |
| result.items[].errors | array<v1ItemError> |  | Массив ошибок. |
| result.total | integer (int32) |  | Идентификатор товара в системе продавца — артикул. |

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
