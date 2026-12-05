---
spec: seller
path: /v1/seller-actions/voucher/get
method: POST
operation_id: SellerActionsVoucherGet
tags: [SellerActions]
deprecated: false
---

# POST /v1/seller-actions/voucher/get

**operationId:** `SellerActionsVoucherGet`  
**Теги:** SellerActions  
**Статус:** актуален

**Получить файл с промокодами в формате CSV**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1872-Novye-metody-dlia-raboty-s-aktsiiami-sellera) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SellerActionsVoucherGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | integer (uint64) | да | Идентификатор акции. Получите значение параметра методом [/v1/seller-actions/list](#operation/SellerActionsList). |

## Ответы

### 200 — Файл с промокодами

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| file | string |  | Ссылка на CSV-файл с промокодами. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
