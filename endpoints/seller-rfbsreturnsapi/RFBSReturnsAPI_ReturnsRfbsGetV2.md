---
spec: seller
path: /v2/returns/rfbs/get
method: POST
operation_id: RFBSReturnsAPI_ReturnsRfbsGetV2
tags: [RFBSReturnsAPI]
deprecated: false
---

# POST /v2/returns/rfbs/get

**operationId:** `RFBSReturnsAPI_ReturnsRfbsGetV2`  
**Теги:** RFBSReturnsAPI  
**Статус:** актуален

**Информация о заявке на возврат**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v2ReturnsRfbsGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| return_id | integer (int64) | да | Идентификатор заявки на возврат. Получите методом [/v2/returns/rfbs/list](#operation/RFBSReturnsAPI_ReturnsRfbsListV2). |

## Ответы

### 200 — Информация о заявке

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| returns.available_actions | array<ReturnsRfbsGetV2ResponseAvailableAction> |  | Данные о доступных действиях с заявкой. |
| returns.available_actions[].id | integer (int32) |  | Идентификатор действия. |
| returns.available_actions[].name | string |  | Название действия. |
| returns.client_name | string |  | Имя покупателя. |
| returns.client_photo | array<string> |  | Ссылки на фотографии товара. |
| returns.client_return_method_type.id | integer (int32) |  | Идентификатор. |
| returns.client_return_method_type.name | string |  | Название. |
| returns.comment | string |  | Комментарий покупателя. |
| returns.created_at | string (date-time) |  | Дата создания заявки. |
| returns.order_number | string |  | Номер заказа. |
| returns.posting_number | string |  | Номер отправления. |
| returns.product.name | string |  | Название товара. |
| returns.product.offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| returns.product.currency_code | string |  | Валюта ваших цен. Cовпадает с валютой, которая установлена в настройках личного кабинета. Возможные значения: - `RUB` — российский рубль, - `BYN` — белорусский рубль, - `KZT` — тенге, - `EUR` — евро, - `USD` — доллар США, - `CNY` — юань. |
| returns.product.price | integer (int32) |  | Цена товара. |
| returns.product.sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| returns.rejection_comment | string |  | Комментарий об отклонении заявки. |
| returns.rejection_reason | array<ReturnsRfbsGetV2ResponseRejectionReason> |  | Данные о причине отклонения заявки. |
| returns.rejection_reason[].hint | string |  | Подсказка о дальнейших действиях с возвратом. |
| returns.rejection_reason[].id | integer (int32) |  | Идентификатор причины. |
| returns.rejection_reason[].is_comment_required | boolean |  | Признак, нужно ли прикладывать комментарий. |
| returns.rejection_reason[].name | string |  | Описание причины. |
| returns.return_method_description | string |  | Способ возврата товара. |
| returns.return_number | string |  | Номер заявки на возврат. |
| returns.return_reason.id | integer (int32) |  | Идентификатор причины. |
| returns.return_reason.is_defect | boolean |  | Признак, является ли товар бракованным. |
| returns.return_reason.name | string |  | Описание причины. |
| returns.ru_post_tracking_number | string |  | Трек-номер почтового отправления. |
| returns.state.state | string |  | Статус. |
| returns.state.state_name | string |  | Название статуса на русском. |
| returns.warehouse_id | integer (int64) |  | Идентификатор склада. |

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
