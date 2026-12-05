---
spec: seller
path: /v6/fbs/posting/product/exemplar/set
method: POST
operation_id: PostingAPI_FbsPostingProductExemplarSetV6
tags: [FBS&rFBSMarks]
deprecated: false
---

# POST /v6/fbs/posting/product/exemplar/set

**operationId:** `PostingAPI_FbsPostingProductExemplarSetV6`  
**Теги:** FBS&rFBSMarks  
**Статус:** актуален

**Проверить и сохранить данные экземпляров**

Асинхронный метод: - для проверки наличия экземпляров в обороте в системе «Честный ЗНАК»; - для сохранения данных экземпляров. Чтобы получить результаты проверок, используйте метод [/v5/fbs/posting/product/exemplar/status](#operation/PostingAPI_FbsPostingProductExemplarStatusV5). Для получения данных о созданных экземплярах, используйте метод [/v6/fbs/posting/product/exemplar/create-or-get](#operation/PostingAPI_FbsPostingProductExemplarCreateOrGetV6). Если у вас несколько одинаковых товаров в отправлении, укажите один `product_id` и массив `exemplars` для каждого товара из отправления. Всегд…

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v6FbsPostingProductExemplarSetV6Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| multi_box_qty | integer (int32) |  | Количество коробок, в которые упакован товар. |
| posting_number | string | да | Номер отправления. |
| products | array<FbsPostingProductExemplarSetV6RequestProducts> | да | Список товаров. |
| products[].exemplars | array<FbsPostingProductExemplarSetV6RequestExemplars> | да | Информация об экземплярах. |
| products[].exemplars[].exemplar_id | integer (int64) | да | Идентификатор экземпляра. |
| products[].exemplars[].gtd | string |  | Номер грузовой таможенной декларации (ГТД). |
| products[].exemplars[].is_gtd_absent | boolean |  | Признак того, что не указан номер грузовой таможенной декларации (ГТД). |
| products[].exemplars[].is_rnpt_absent | boolean |  | Признак того, что не указан регистрационный номер партии товара (РНПТ). |
| products[].exemplars[].marks | array<ExemplarsMarks> |  | Список контрольных идентификационных знаков (КИЗ) и других маркировок в одном экземпляре. |
| products[].exemplars[].rnpt | string |  | Регистрационный номер партии товара (РНПТ). |
| products[].exemplars[].weight | number (float) |  | Фактический вес экземпляра. |
| products[].product_id | integer (int64) | да | Идентификатор товара в системе Ozon — SKU. |

## Ответы

### 200 — Запрос обработан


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
