---
spec: seller
path: /v1/posting/digital/codes/upload
method: POST
operation_id: UploadPostingCodes
tags: [Digital]
deprecated: false
---

# POST /v1/posting/digital/codes/upload

**operationId:** `UploadPostingCodes`  
**Теги:** Digital  
**Статус:** актуален

**Загрузить коды цифровых товаров для отправления**

Метод доступен только продавцам, работающим с цифровыми товарами. Вы можете загрузить коды цифровых товаров в течение 24 часов с момента получения заказа. Передайте все коды цифровых товаров к каждому товару в заказе за один запрос. Если передадите не все коды, запрос вернётся с ошибкой.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1UploadPostingCodesRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| exemplars_by_sku | array<UploadPostingCodesRequestPostingLineExemplarInfo> |  | Данные о кодах цифрового товара по SKU. |
| exemplars_by_sku[].exemplar_keys | array<string> |  | Список кодов цифрового товара. Количество кодов должно совпадать со значением параметра `exemplar_qty`. |
| exemplars_by_sku[].exemplar_qty | integer (int32) | да | Количество кодов цифрового товара, которые вы передаёте покупателю. Сумма значений в параметрах `exemplar_qty ` и `not_available_exemplar_qty` должна равняться количеству кодов в заказе. Получите это значение в параметре `required_qty_for_digital_code` в ответе метода [/v1/posting/digital/list](#operation/ListPostingCodes). |
| exemplars_by_sku[].not_available_exemplar_qty | integer (int32) | да | Количество кодов цифрового товара, которые вы не можете передать покупателю. Сумма значений в параметрах `exemplar_qty ` и `not_available_exemplar_qty` должна равняться количеству кодов в заказе. Получите это значение в параметре `required_qty_for_digital_code` в ответе метода [/v1/posting/digital/list](#operation/ListPostingCodes). |
| exemplars_by_sku[].sku | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |
| posting_number | string |  | Номер отправления. |

## Ответы

### 200 — Коды цифровых товаров загружены

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| exemplars_by_sku | array<UploadPostingCodesResponsePostingExemplarInfo> |  | Данные о кодах цифрового товара по SKU. |
| exemplars_by_sku[].failed_exemplars | array<PostingExemplarInfoExemplarError> |  | Список кодов цифровых товаров с ошибками. |
| exemplars_by_sku[].failed_exemplars | array<PostingExemplarInfoExemplarError> |  | Список кодов цифровых товаров с ошибками. |
| exemplars_by_sku[].received_qty | integer (int32) |  | Количество кодов цифрового товара, которые были приняты. |
| exemplars_by_sku[].rejected_qty | integer (int32) |  | Количество кодов цифровых товаров, которые не были приняты или переданы. |
| exemplars_by_sku[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
