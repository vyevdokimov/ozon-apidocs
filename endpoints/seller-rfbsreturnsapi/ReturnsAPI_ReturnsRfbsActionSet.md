---
spec: seller
path: /v1/returns/rfbs/action/set
method: POST
operation_id: ReturnsAPI_ReturnsRfbsActionSet
tags: [RFBSReturnsAPI]
deprecated: false
---

# POST /v1/returns/rfbs/action/set

**operationId:** `ReturnsAPI_ReturnsRfbsActionSet`  
**Теги:** RFBSReturnsAPI  
**Статус:** актуален

**Передать доступные действия для rFBS возвратов**

Метод для передачи действий для возврата rFBS.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1ReturnsRfbsActionSetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| comment | string |  | Комментарий продавца. Обязателен для `id: -1` и `id: -10`. |
| compensation_amount | number (double) |  | Сумма компенсации. Обязательна для `id: 1020`. |
| id | integer (int32) |  | Идентификатор действия. Получите доступные действия `returns.available_actions` методом [/v2/returns/rfbs/get](#operation/RFBSReturnsAPI_ReturnsRfbsGetV2). |
| rejection_reason_id | integer (int32) |  | Идентификатор причины отмены. Обязателен для `id: -1` и `id: -10`. Получите возможные причины отмены `returns.rejection_reason` методом [/v2/returns/rfbs/get](#operation/RFBSReturnsAPI_ReturnsRfbsGetV2). |
| return_for_back_way | number (double) |  | Сумма, возмещаемая покупателю за пересылку товара. Отрицательные значения приравниваются к `0`. |
| return_id | integer (int64) | да | Идентификатор заявки на возврат. |

## Ответы

### 200 — Действие передано


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
