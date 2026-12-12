---
spec: seller
path: /v1/fbp/draft/drop-off/registrate
method: POST
operation_id: FbpDraftDropOffRegistrate
tags: [DraftDropOffFBP]
deprecated: false
---

# POST /v1/fbp/draft/drop-off/registrate

**operationId:** `FbpDraftDropOffRegistrate`  
**Теги:** DraftDropOffFBP  
**Статус:** актуален

**Перевести черновик в действующую поставку**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpDraftDropOffRegistrateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| row_version | integer (int64) | да | Идентификатор актуальной версии черновика. |
| supply_id | string | да | Идентификатор заявки на поставку. |

## Ответы

### 200 — Успешно

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error.bundle_errors | array<v1FbpDraftDropOffRegistrateResponseRegistrationErrorBundleError> |  | Ошибки провалидированного списка товаров. |
| error.bundle_errors[].errors | array<v1BundleItemErrorEnum> |  | Ошибки: - `BUNDLE_ITEM_ERROR_UNSPECIFIED` — не определена; - `OUT_OF_ASSORTMENT` — товара нет в ассортименте поставки; - `INVALID` — неверный статус; - `INCOMPATIBLE_WAREHOUSE` — неверный идентификатор склада; - `INVALID_BARCODE` — штрихкод не указан; - `MULTIPLICITY` — количество товара не кратно упаковке; - `NO_PRICE` — цена не указана; - `BANNED` — товар заблокирован; - `ZERO_QUANTITY` — количество товара не может быть 0; - `QUANTITY_GREATER_THEN_MAX` — превышено максимальное количество товара для одного SKU; - `NO_SALES` — у товара нет продаж больше 60 дней; - `SURPLUS` — товаров на склад… |
| error.bundle_errors[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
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
