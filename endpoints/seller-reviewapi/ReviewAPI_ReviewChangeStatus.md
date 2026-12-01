---
spec: seller
path: /v1/review/change-status
method: POST
operation_id: ReviewAPI_ReviewChangeStatus
tags: [ReviewAPI]
deprecated: true
---

# POST /v1/review/change-status

**operationId:** `ReviewAPI_ReviewChangeStatus`  
**Теги:** ReviewAPI  
**Статус:** устарел (deprecated)

**Изменить статус отзывов**

Метод устаревает. Переключитесь на /v2/review/change-status . Доступно для продавцов с подпиской [Управление отзывами](https://seller-edu.ozon.ru/libra/seller-rating/podpiska-upravlenie-otzyvami) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro).

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1ReviewChangeStatusRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| review_ids | array<string> | да | Массив с идентификаторами отзывов от 1 до 100. |
| status | string | да | Статус отзыва: - `PROCESSED` — обработанный, - `UNPROCESSED` — необработанный. |

## Ответы

### 200 — Статус изменён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| — | object |  |  |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
