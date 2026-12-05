---
spec: seller
path: /v1/warehouse/fbs/pickup/history/list
method: POST
operation_id: WarehouseFbsPickUpHistoryList
tags: [FBSWarehouseSetup]
deprecated: false
---

# POST /v1/warehouse/fbs/pickup/history/list

**operationId:** `WarehouseFbsPickUpHistoryList`  
**Теги:** FBSWarehouseSetup  
**Статус:** актуален

**Получить историю отгрузок курьерам**

[Подробнее об отгрузках курьеру в Базе знаний продавца](https://seller-edu.ozon.ru/fbs/ozon-logistika/otgruzka-kyruery)

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseFbsPickUpHistoryListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.planned_date | string |  | Дата отгрузки. |
| filter.warehouse_id | array<string> |  | Идентификаторы складов. |
| filter.was_planned | boolean |  | `true`, если отгрузка запланирована. |
| limit | integer (int64) | да | Количество значений на странице. |

## Ответы

### 200 — История отгрузок

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.cursor | string |  | Указатель для выборки следующих данных. |
| result.history | array<WarehouseFbsPickUpHistoryListResponseHistoryEntity> |  | История отгрузок. |
| result.history[].planned_date | string |  | Дата отгрузки в формате `YYYY-MM-DD`. |
| result.history[].status | string |  | Статус отгрузки: - `courier_called` — продавец вызвал курьера самостоятельно; - `courier_cancelled` — продавец отменил курьера; - `courier_assigned` — Ozon назначил курьера автоматически; - `courier_not_assigned` — курьер не назначен. |
| result.history[].updated_at | string (date-time) |  | Дата и время обновления отгрузки. |
| result.history[].warehouse_id | integer (int64) |  | Идентификатор склада. |
| result.history[].warehouse_name | string |  | Название склада. |
| result.history[].was_planned | boolean |  | `true`, если отгрузка запланирована. |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
