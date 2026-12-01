---
spec: seller
path: /v1/fbp/draft/pick-up/create
method: POST
operation_id: FbpAPI_FbpDraftPickupCreate
tags: [DraftPickupFBP]
deprecated: false
---

# POST /v1/fbp/draft/pick-up/create

**operationId:** `FbpAPI_FbpDraftPickupCreate`  
**Теги:** DraftPickupFBP  
**Статус:** актуален

**Создать черновик заявки на pick-up поставку**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpDraftPickupCreateRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| bundle_id | string | да | Идентификатор состава поставки. |
| delivery_details.address | string | да | Адрес. |
| delivery_details.comment | string | да | Комментарий. |
| delivery_details.date | string (date-time) | да | Дата доставки. |
| delivery_details.sender_name | string | да | ФИО отправителя. |
| delivery_details.sender_phone | string | да | Номер телефона отправителя. |
| package_units_count | integer (int32) | да | Количество грузомест. |
| warehouse_id | integer (int64) | да | Идентификатор склада. |

## Ответы

### 200 — Черновик создан

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| draft_id | integer (int64) |  | Идентификатор черновика заявки на поставку. |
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
