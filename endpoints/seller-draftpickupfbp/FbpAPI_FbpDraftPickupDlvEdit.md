---
spec: seller
path: /v1/fbp/draft/pick-up/dlv/edit
method: POST
operation_id: FbpAPI_FbpDraftPickupDlvEdit
tags: [DraftPickupFBP]
deprecated: false
---

# POST /v1/fbp/draft/pick-up/dlv/edit

**operationId:** `FbpAPI_FbpDraftPickupDlvEdit`  
**Теги:** DraftPickupFBP  
**Статус:** актуален

**Изменить черновик заявки на pick-up поставку**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1FbpDraftPickupDlvEditRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| pickup_details.address | string | да | Адрес. |
| pickup_details.comment | string | да | Комментарий. |
| pickup_details.date | string (date-time) | да | Дата доставки. |
| pickup_details.sender_name | string | да | ФИО отправителя. |
| pickup_details.sender_phone | string | да | Номер телефона отправителя. |
| row_version | integer (int64) | да | Идентификатор актуальной версии черновика. |
| supply_id | string | да | Идентификатор поставки. |

## Ответы

### 200 — Информация отредактирована

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| row_version | integer (int64) |  | Идентификатор актуальной версии черновика. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
