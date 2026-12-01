---
spec: seller
path: /v1/review/count
method: POST
operation_id: ReviewAPI_ReviewCount
tags: [ReviewAPI]
deprecated: true
---

# POST /v1/review/count

**operationId:** `ReviewAPI_ReviewCount`  
**Теги:** ReviewAPI  
**Статус:** устарел (deprecated)

**Количество отзывов по статусам**

Метод устаревает. Переключитесь на /v2/review/count . Доступно для продавцов с подпиской [Управление отзывами](https://seller-edu.ozon.ru/libra/seller-rating/podpiska-upravlenie-otzyvami) или [Premium Pro](https://seller-edu.ozon.ru/seller-rating/about-rating/podpiska-premium-pro).

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Количество обработанных и необработанных отзывов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| processed | integer (int32) |  | Количество обработанных отзывов. |
| total | integer (int32) |  | Количество всех отзывов. |
| unprocessed | integer (int32) |  | Количество необработанных отзывов. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
