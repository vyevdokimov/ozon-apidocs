---
spec: seller
path: /v2/returns/rfbs/list
method: POST
operation_id: RFBSReturnsAPI_ReturnsRfbsListV2
tags: [RFBSReturnsAPI]
deprecated: false
---

# POST /v2/returns/rfbs/list

**operationId:** `RFBSReturnsAPI_ReturnsRfbsListV2`  
**Теги:** RFBSReturnsAPI  
**Статус:** актуален

**Список заявок на возврат**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2ReturnsRfbsListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| filter.posting_number | string |  | Номер отправления. |
| filter.group_state | array<string> |  | Фильтр по статусам заявок: - `All` — все заявки. - `New` — новые. - `Delivering` — в пути. - `Checkout` — на проверке. - `Arbitration` — спорные. - `Approved` — согласованные. - `Rejected` — отклонённые. |
| filter.created_at.from | string (date-time) |  | Дата начала периода. |
| filter.created_at.to | string (date-time) |  | Дата окончания периода. |
| last_id | integer (int32) |  | Идентификатор последнего значения на странице — `return_id`. Оставьте это поле пустым при выполнении первого запроса. |
| limit | integer (int32) | да | Количество значений в ответе. |

## Ответы

### 200 — Список заявок на возврат

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| returns.client_name | string |  | Имя покупателя. |
| returns.created_at | string (date-time) |  | Дата создания заявки. |
| returns.order_number | string |  | Номер заказа. |
| returns.posting_number | string |  | Номер отправления. |
| returns.product.name | string |  | Название товара. |
| returns.product.offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| returns.product.currency_code | string |  | Валюта ваших цен. Cовпадает с валютой, которая установлена в настройках личного кабинета. Возможные значения: - `RUB` — российский рубль, - `BYN` — белорусский рубль, - `KZT` — тенге, - `EUR` — евро, - `USD` — доллар США, - `CNY` — юань. |
| returns.product.price | integer (int32) |  | Цена товара. |
| returns.product.sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| returns.return_id | integer (int64) |  | Идентификатор заявки на возврат. |
| returns.return_number | string |  | Номер заявки на возврат. |
| returns.state.group_state | string |  | Статус заявки по применённому фильтру. |
| returns.state.money_return_state_name | string |  | Статус возврата денег. |
| returns.state.state | string |  | Статус заявки. |
| returns.state.state_name | string |  | Название статуса заявки на русском. |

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
