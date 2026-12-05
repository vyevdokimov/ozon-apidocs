---
spec: seller
path: /v1/assembly/carriage/product/list
method: POST
operation_id: AssemblyCarriageProductList
tags: [DeliveryFBS]
deprecated: false
---

# POST /v1/assembly/carriage/product/list

**operationId:** `AssemblyCarriageProductList`  
**Теги:** DeliveryFBS  
**Статус:** актуален

**Получить список товаров в отгрузке**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1AssemblyCarriageProductListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.carriage_id | integer (int64) | да | Идентификатор перевозки. |
| filter.cutoff_from | string (date-time) |  | Фильтр по времени, до которого продавцу нужно собрать заказ. Начало периода. Формат: `YYYY-MM-DDThh:mm:ss.mcsZ`. Пример: `2020-03-18T07:34:50.359Z`. |
| filter.cutoff_to | string (date-time) |  | Фильтр по времени, до которого продавцу нужно собрать заказ. Конец периода. Формат: `YYYY-MM-DDThh:mm:ss.mcsZ`. Пример: `2020-03-18T07:34:50.359Z`. |
| filter.delivery_method_id | integer (int64) |  | Идентификатор метода доставки. Можно получить с помощью метода [/v1/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodList). |
| limit | integer (int64) | да | Количество значений на странице. |

## Ответы

### 200 — Список товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. Если параметр пустой, данных больше нет. |
| products | array<v1AssemblyCarriageProductListResponseProduct> |  | Список товаров. |
| products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| products[].picture_url | string |  | Ссылка на изображение товара. |
| products[].posting_numbers | array<string> |  | Номера отправлений. |
| products[].product_name | string |  | Название товара. |
| products[].quantity | integer (int64) |  | Количество товара. |
| products[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
