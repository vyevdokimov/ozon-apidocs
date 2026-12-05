---
spec: seller
path: /v1/fbp/draft/direct/create
method: POST
operation_id: FbpDraftDirectCreate
tags: [DraftDirectFBP]
deprecated: false
---

# POST /v1/fbp/draft/direct/create

**operationId:** `FbpDraftDirectCreate`  
**Теги:** DraftDirectFBP  
**Статус:** актуален

**Создать черновик заявки на поставку без указания способа доставки**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpDraftDirectCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| bundle_id | string | да | Идентификатор провалидированного списка товаров. Чтобы получить, используйте метод [/v1/fbp/draft/direct/product/validate](#operation/FbpDraftDirectProductValidate). |
| delivery_details.timeslot_start | string (date-time) | да | Начало таймслота доставки. |
| package_units_count | integer (int32) | да | Количество единиц упаковки. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Черновик создан

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| draft_id | integer (int64) |  | Идентификатор черновика. |
| row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |
| supply_id | string |  | Идентификатор поставки. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
