---
spec: seller
path: /v1/finance/accrual/types
method: POST
operation_id: GetFinanceAccrualTypes
tags: [BetaMethod]
deprecated: false
---

# POST /v1/finance/accrual/types

**operationId:** `GetFinanceAccrualTypes`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить справочник начислений**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2008-Novye-beta-metody-dlia-polucheniia-nachislenii/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Справочник начислений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| accrual_types | array<finance.v1.GetFinanceAccrualTypesResponse.AccrualType> |  | Информация о начислениях. |
| accrual_types[].description | string |  | Описание начисления. |
| accrual_types[].id | integer (int32) |  | Идентификатор начисления. |
| accrual_types[].name | string |  | Название начисления. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
