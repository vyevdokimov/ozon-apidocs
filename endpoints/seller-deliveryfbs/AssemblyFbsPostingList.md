---
spec: seller
path: /v1/assembly/fbs/posting/list
method: POST
operation_id: AssemblyFbsPostingList
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/assembly/fbs/posting/list

**operationId:** `AssemblyFbsPostingList`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Получить список отправлений**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1AssemblyFbsPostingListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.cutoff_from | string (date-time) | да | Фильтр по времени, до которого продавцу нужно собрать заказ. Начало периода. Формат: `YYYY-MM-DDThh:mm:ss.mcsZ`. Пример: `2020-03-18T07:34:50.359Z`. |
| filter.cutoff_to | string (date-time) | да | Фильтр по времени, до которого продавцу нужно собрать заказ. Конец периода. Формат: `YYYY-MM-DDThh:mm:ss.mcsZ`. Пример: `2020-03-18T07:34:50.359Z`. |
| filter.delivery_method_id | integer (int64) |  | Идентификатор способа доставки. Можно получить с помощью метода [/v1/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodList). |
| limit | integer (int64) | да | Количество значений на странице. |
| sort_dir | object (v1AssemblyFbsPostingListRequestSortDirEnum) | да |  |

## Ответы

### 200 — Список отправлений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. Если параметр пустой, данных больше нет. |
| cutoff | string (date-time) |  | Время, до которого продавцу нужно собрать заказ. |
| postings | array<v1AssemblyFbsPostingListResponsePosting> |  | Список отправлений. |
| postings[].assembly_code | string |  | Код листа подбора. |
| postings[].posting_number | string |  | Номер отправления. |
| postings[].products | array<v1AssemblyFbsPostingListResponsePostingProduct> |  | Список товаров. |
| postings[].products | array<v1AssemblyFbsPostingListResponsePostingProduct> |  | Список товаров. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
