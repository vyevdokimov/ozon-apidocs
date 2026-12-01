---
spec: seller
path: /v1/posting/fbs/pick-up-code/verify
method: POST
operation_id: PostingAPI_PostingFBSPickupCodeVerify
tags: [FBS]
deprecated: false
---

# POST /v1/posting/fbs/pick-up-code/verify

**operationId:** `PostingAPI_PostingFBSPickupCodeVerify`  
**Теги:** FBS  
**Статус:** актуален

**Проверить код курьера**

Метод позволяет проверить код курьера при передаче отправлений realFBS Express. Подробнее о передаче отправлений в [Базе знаний продавца](https://seller-edu.ozon.ru/contract-for-sellers/regulations-fbs-realfbs/reglament-prodaji-so-svoego-sklada-fbs-express#7-порядок-передачи-отправлении-через-партнёров-ozon-при-экспресс-доставке).

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1PostingFBSPickupCodeVerifyRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| pickup_code | string | да | Код курьера. |
| posting_number | string | да | Номер отправления. |

## Ответы

### 200 — Результат проверки

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| valid | boolean |  | `true`, если код корректный. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
