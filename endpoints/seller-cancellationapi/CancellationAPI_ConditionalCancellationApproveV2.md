---
spec: seller
path: /v2/conditional-cancellation/approve
method: POST
operation_id: CancellationAPI_ConditionalCancellationApproveV2
tags: [CancellationAPI]
deprecated: false
---

# POST /v2/conditional-cancellation/approve

**operationId:** `CancellationAPI_ConditionalCancellationApproveV2`  
**Теги:** CancellationAPI  
**Статус:** актуален

**Подтвердить заявку на отмену rFBS**

Метод позволяет согласовать заявку на отмену в статусе `ON_APPROVAL`. Заказ будет отменён, а деньги вернутся покупателю.

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Заявка подтверждена


### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
