---
spec: seller
path: /v1/fbp/order/drop-off/dlv/edit
method: POST
operation_id: FbpAPI_FbpOrderDropOffDlvEdit
tags: [OrderDropOffFBP]
deprecated: false
---

# POST /v1/fbp/order/drop-off/dlv/edit

**operationId:** `FbpAPI_FbpOrderDropOffDlvEdit`  
**Теги:** OrderDropOffFBP  
**Статус:** актуален

**Отредактировать информацию о поставке на drop-off пункт**

Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1FbpOrderDropOffDlvEditRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| drop_off_date | string | да | Дата прибытия поставки на drop-off пункт. |
| row_version | integer (int64) | да | Идентификатор актуальной версии черновика. |
| supply_id | string | да | Идентификатор поставки. |

## Ответы

### 200 — Информация передана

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
