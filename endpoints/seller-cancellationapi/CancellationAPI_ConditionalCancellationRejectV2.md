---
spec: seller
path: /v2/conditional-cancellation/reject
method: POST
operation_id: CancellationAPI_ConditionalCancellationRejectV2
tags: [CancellationAPI]
deprecated: false
---

# POST /v2/conditional-cancellation/reject

**operationId:** `CancellationAPI_ConditionalCancellationRejectV2`  
**Теги:** CancellationAPI  
**Статус:** актуален

**Отклонить заявку на отмену rFBS**

Метод позволяет отклонить заявку на отмену в статусе `ON_APPROVAL`. В параметре `comment` опишите причину. Заказ останется в том же статусе, и его нужно будет доставить покупателю.

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Заявка отклонена


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
