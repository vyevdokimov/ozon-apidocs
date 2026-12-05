---
spec: seller
path: /v1/fbp/warehouse/list
method: POST
operation_id: FbpWarehouseList
tags: [DeliveryFBPDraft]
deprecated: false
---

# POST /v1/fbp/warehouse/list

**operationId:** `FbpWarehouseList`  
**Теги:** DeliveryFBPDraft  
**Статус:** актуален

**Получить список партнёрских складов**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1700-FBP-metody/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Список партнёрских складов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| warehouses | array<FbpWarehouseListResponseWarehouse> |  | Список складов. |
| warehouses[].address_detailing.city | string |  | Город. |
| warehouses[].address_detailing.country | string |  | Страна. |
| warehouses[].address_detailing.house | string |  | Дом. |
| warehouses[].address_detailing.region | string |  | Регион. |
| warehouses[].address_detailing.street | string |  | Улица. |
| warehouses[].address_detailing.zipcode | string |  | Почтовый индекс. |
| warehouses[].id | integer (int64) |  | Идентификатор склада. |
| warehouses[].is_bonded | boolean |  | `true`, если склад бондовый. |
| warehouses[].name | string |  | Название склада. |
| warehouses[].partner_name | string |  | Название партнёра. |
| warehouses[].supply_types | array<integer> |  | Тип поставки. |
| warehouses[].timezone_name | string |  | Часовой пояс склада. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
