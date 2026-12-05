---
spec: seller
path: /v1/assembly/carriage/posting/list
method: POST
operation_id: AssemblyCarriagePostingList
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/assembly/carriage/posting/list

**operationId:** `AssemblyCarriagePostingList`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Получить список отправлений в отгрузке**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1AssemblyCarriagePostingListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.carriage_id | integer (int64) | да | Идентификатор перевозки. |
| filter.cutoff_from | string (date-time) |  | Фильтр по времени, до которого продавцу нужно собрать заказ. Начало периода. Формат: `YYYY-MM-DDThh:mm:ss.mcsZ`. Пример: `2020-03-18T07:34:50.359Z`. |
| filter.cutoff_to | string (date-time) |  | Фильтр по времени, до которого продавцу нужно собрать заказ. Конец периода. Формат: `YYYY-MM-DDThh:mm:ss.mcsZ`. Пример: `2020-03-18T07:34:50.359Z`. |
| filter.delivery_method_id | integer (int64) |  | Идентификатор способа доставки. Можно получить с помощью метода [/v1/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodList). |
| limit | integer (int64) | да | Количество значений на странице. |

## Ответы

### 200 — Список отправлений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| can_print_mass_label | boolean |  | `true`, если можно распечатать этикетки массово. |
| cursor | string |  | Указатель для выборки следующих данных. Если параметр пустой, данных больше нет. |
| postings | array<v1AssemblyCarriagePostingListResponsePosting> |  | Список отправлений. |
| postings[].assembly_code | string |  | Код листа подбора. |
| postings[].can_print_label | boolean |  | `true`, если можно распечатать этикетку. |
| postings[].posting_number | string |  | Номер отправления. |
| postings[].products | array<v1AssemblyCarriagePostingListResponsePostingProduct> |  | Список товаров. |
| postings[].products | array<v1AssemblyCarriagePostingListResponsePostingProduct> |  | Список товаров. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
