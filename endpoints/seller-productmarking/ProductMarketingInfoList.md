---
spec: seller
path: /v1/product/marking/info/list
method: POST
operation_id: ProductMarketingInfoList
tags: [ProductMarking]
deprecated: false
---

# POST /v1/product/marking/info/list

**operationId:** `ProductMarketingInfoList`  
**Теги:** ProductMarking  
**Статус:** актуален

**Получить информацию о маркировке товаров**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2442-Novye-metody-po-rabote-s-GTIN/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `product.v1.ProductMarketingInfoListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.block_status | array<product.v1.ProductMarketingInfoListRequest.Filter.BlockStatus.Enum> |  | Статус товара: - `ON_MARKET` — прошёл проверку; - `HIDE_SOON` — скоро скроем; - `HIDDEN` — скрыт. |
| filter.block_status | array<product.v1.ProductMarketingInfoListRequest.Filter.BlockStatus.Enum> |  | Статус товара: - `ON_MARKET` — прошёл проверку; - `HIDE_SOON` — скоро скроем; - `HIDDEN` — скрыт. |
| filter.marking_filter | object (product.v1.ProductMarketingInfoListRequest.Filter.MarketingFilter.Enum) |  |  |
| filter.tracking_systems | array<product.v1.ProductMarketingInfoListRequest.Filter.TrackingSystem.Enum> |  | Система отслеживания: - `MERCURY` — «Меркурий»; - `RNPT` — регистрационный номер партии товара (РНПТ). |
| filter.tracking_systems | array<product.v1.ProductMarketingInfoListRequest.Filter.TrackingSystem.Enum> |  | Система отслеживания: - `MERCURY` — «Меркурий»; - `RNPT` — регистрационный номер партии товара (РНПТ). |
| limit | integer (int32) |  | Максимальное количество элементов в ответе. |
| skus | array<string> |  | Список идентификаторов товаров в системе Ozon — SKU. |

## Ответы

### 200 — Информация о маркировке товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| response | array<product.v1.ProductMarketingInfoListResponse.Response> |  | Информация о маркировке товаров. |
| response[].blocked_status | object (product.v1.ProductMarketingInfoListResponse.Response.BlockedStatus.Enum) |  |  |
| response[].cis_count | integer (int32) |  | Количество контрольных идентификационных знаков (КИЗ). |
| response[].gtins | array<product.v1.ProductMarketingInfoListResponse.Response.Gtin> |  | Информация о GTIN. |
| response[].gtins | array<product.v1.ProductMarketingInfoListResponse.Response.Gtin> |  | Информация о GTIN. |
| response[].is_editable | boolean |  | `true`, если маркировку можно редактировать. |
| response[].is_item_expiring | boolean |  | `true`, если у товара есть срок годности. |
| response[].is_marking | boolean |  | `true`, если для товара нужен код маркировки. |
| response[].is_mercury | boolean |  | `true`, если товар с сертификацией в системе «Меркурий». |
| response[].is_rnpt | boolean |  | `true`, если товар прослеживается по регистрационному номеру партии товара (РНПТ). |
| response[].marking_code_type | object (product.v1.ProductMarketingInfoListResponse.Response.MarketingCodeType.Enum) |  |  |
| response[].marking_data_type | object (product.v1.ProductMarketingInfoListResponse.Response.MarketingDataType.Enum) |  |  |
| response[].okpd2 | string |  | Код ОКПД 2. |
| response[].restriction_date | string (date-time) |  | Дата и время ограничительных мер. После этой даты продажа без маркировки запрещена. |
| response[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| response[].tnved | string |  | Код ТН ВЭД. |
| response[].validation_statuses | array<product.v1.ProductMarketingInfoListResponse.Response.ValidationStatus.Enum> |  | Статус проверки в системе маркировки: - `UNSPECIFIED` — не определён; - `INN_NOT_REGISTERED` — ИНН не зарегистрирован; - `GTIN_NOT_REGISTERED` — нет зарегистрированного GTIN; - `TNVED_IS_EMPTY` — отсутствует ТН ВЭД; - `MULTIPLE_REGISTERED_GTINS` — несколько конфликтующих зарегистрированных GTIN; - `INN_PENDING` — ожидаем завершения проверки регистрации ИНН; - `GTIN_PENDING` — ожидаем завершения проверки регистрации GTIN. |
| response[].validation_statuses | array<product.v1.ProductMarketingInfoListResponse.Response.ValidationStatus.Enum> |  | Статус проверки в системе маркировки: - `UNSPECIFIED` — не определён; - `INN_NOT_REGISTERED` — ИНН не зарегистрирован; - `GTIN_NOT_REGISTERED` — нет зарегистрированного GTIN; - `TNVED_IS_EMPTY` — отсутствует ТН ВЭД; - `MULTIPLE_REGISTERED_GTINS` — несколько конфликтующих зарегистрированных GTIN; - `INN_PENDING` — ожидаем завершения проверки регистрации ИНН; - `GTIN_PENDING` — ожидаем завершения проверки регистрации GTIN. |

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
