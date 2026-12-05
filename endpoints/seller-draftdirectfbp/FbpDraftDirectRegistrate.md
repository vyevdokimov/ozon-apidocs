---
spec: seller
path: /v1/fbp/draft/direct/registrate
method: POST
operation_id: FbpDraftDirectRegistrate
tags: [DraftDirectFBP]
deprecated: false
---

# POST /v1/fbp/draft/direct/registrate

**operationId:** `FbpDraftDirectRegistrate`  
**Теги:** DraftDirectFBP  
**Статус:** актуален

**Перевести черновик в действующую поставку**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpDraftDirectRegistrateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| row_version | integer (int64) | да | Идентификатор актуальной версии черновика. |
| supply_id | string | да | Идентификатор поставки. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error.bundle_errors | array<v1FbpDraftDirectRegistrateResponseRegistrationErrorBundleError> |  | Ошибки провалидированного списка товара. |
| error.bundle_errors[].errors | array<v1BundleItemErrorEnum> |  | Ошибка: - `BUNDLE_ITEM_ERROR_UNSPECIFIED` — не определена; - `OUT_OF_ASSORTMENT` — товар не найден; - `INVALID` — товар не создан; - `INCOMPATIBLE_WAREHOUSE` — неверный идентификатор склада; - `INVALID_BARCODE` — не указан штрихкод; - `MULTIPLICITY` — количество товара не кратно требуемой партии; - `NO_PRICE` — не указана цена; - `BANNED` — товар не доступен к продаже или поставке на выбранный склад; - `ZERO_QUANTITY` — количество товаров в поставке равно 0; - `QUANTITY_GREATER_THEN_MAX` — количество товаров одной SKU больше максимального значения; - `NO_SALES` — у товара нет продаж больше 60… |
| error.bundle_errors[].sku | integer (int64) |  | Идентификатор товара — SKU. |
| error.order_error | object (v1OrderErrorTypeEnum) |  |  |
| is_error | boolean |  | `true`, если есть ошибка. |
| row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
