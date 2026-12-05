---
spec: seller
path: /v1/warehouse/rfbs/return-point/list
method: POST
operation_id: WarehouseRfbsReturnPointList
tags: [BetaMethod]
deprecated: false
---

# POST /v1/warehouse/rfbs/return-point/list

**operationId:** `WarehouseRfbsReturnPointList`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить список пунктов возврата для склада rFBS**

Используйте метод при создании и обновлении складов rFBS и rFBS Express. Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2369-Novyi-beta-metod-dlia-polucheniia-vozvratnykh-tochek-dlia-rfbs-ekspress/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1WarehouseRfbsReturnPointListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filters.address | string |  | Адрес пункта возврата. |
| filters.coordinates.latitude | number (double) | да | Широта. |
| filters.coordinates.longitude | number (double) | да | Долгота. |
| filters.country_code | string | да | Код страны в формате ISO 2. |
| filters.ids | array<string> |  | Идентификаторы пунктов возврата. |
| filters.types | array<v1WarehouseRfbsReturnPointListRequestFiltersTypesEnum> |  | Тип пункта возврата: - `PVZ` — пункт выдачи заказов; - `PPZ` — пункт приёма заказов. |
| filters.types | array<v1WarehouseRfbsReturnPointListRequestFiltersTypesEnum> |  | Тип пункта возврата: - `PVZ` — пункт выдачи заказов; - `PPZ` — пункт приёма заказов. |
| filters.warehouse_id | integer (int64) |  | Идентификатор склада. Передайте его, если нужно получить пункты возврата для обновления склада. Для нового склада передавать не нужно. |
| last_id | integer (int64) |  | Идентификатор последнего значения на странице. |
| limit | integer (int32) | да | Количество значений в ответе. |

## Ответы

### 200 — Список пунктов возврата

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| points | array<v1WarehouseRfbsReturnPointListResponsePoints> |  | Список пунктов возврата. |
| points[].address | string |  | Адрес пункта возврата. |
| points[].coordinates.latitude | number (double) |  | Широта. |
| points[].coordinates.longitude | number (double) |  | Долгота. |
| points[].id | integer (int64) |  | Идентификатор пункта возврата. |
| points[].name | string |  | Название пункта возврата. |
| points[].type | object (v1WarehouseRfbsReturnPointListResponsePointsTypeEnum) |  |  |
| points[].utc_offset | integer (int32) |  | Смещение часового пояса от UTC-0 в минутах. |
| points[].working_days | array<v1WarehouseRfbsReturnPointListResponsePointsWorkingDays> |  | Рабочие дни пункта возврата. |
| points[].working_days | array<v1WarehouseRfbsReturnPointListResponsePointsWorkingDays> |  | Рабочие дни пункта возврата. |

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
