---
spec: seller
path: /v1/returns/list
method: POST
operation_id: returnsList
tags: [ReturnsAPI]
deprecated: false
---

# POST /v1/returns/list

**operationId:** `returnsList`  
**Теги:** ReturnsAPI  
**Статус:** актуален

**Информация о возвратах FBO и FBS**

Метод для получения информации о возвратах FBO и FBS.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1GetReturnsListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.logistic_return_date.time_from | string (date-time) |  | Начало периода. |
| filter.logistic_return_date.time_to | string (date-time) |  | Окончание периода. |
| filter.storage_tariffication_start_date.time_from | string (date-time) |  | Начало периода. |
| filter.storage_tariffication_start_date.time_to | string (date-time) |  | Окончание периода. |
| filter.visual_status_change_moment.time_from | string (date-time) |  | Начало периода. |
| filter.visual_status_change_moment.time_to | string (date-time) |  | Окончание периода. |
| filter.order_id | integer (int64) |  | Фильтр по идентификатору заказа. |
| filter.posting_numbers | array<string> |  | Фильтр по номеру отправления. Передавайте не больше 50 постингов. |
| filter.product_name | string |  | Фильтр по названию товара. |
| filter.offer_id | string |  | Фильтр по артикулу товара. |
| filter.visual_status_name | string |  | Фильтр по статусу возврата: - `DisputeOpened` — открыт спор с покупателем; - `OnSellerApproval` — на согласовании у продавца; - `ArrivedAtReturnPlace` — в пункте выдачи; - `OnSellerClarification` — на уточнении у продавца; - `OnSellerClarificationAfterPartialCompensation` — на уточнении у продавца после частичной компенсации; - `OfferedPartialCompensation` — предложена частичная компенсация; - `ReturnMoneyApproved` — одобрен возврат денег; - `PartialCompensationReturned` — вернули часть денег; - `CancelledDisputeNotOpen` — возврат отклонён, спор не открыт; - `Rejected` — заявка отклонена; - `… |
| filter.warehouse_id | integer (int64) |  | Фильтр по идентификатору склада. Можно получить с помощью метода [/v1/warehouse/list](#operation/WarehouseAPI_WarehouseList). |
| filter.barcode | string |  | Фильтр по штрихкоду возвратной этикетки. |
| filter.return_schema | string |  | Фильтр по схеме доставки: `FBS` или `FBO`. |
| filter.compensation_status_id | integer (int32) |  | Фильтр по статусу компенсации: - `1` — отправлена; - `2` — получена; - `3` — отменена; - `4` — проведена декомпенсация. |
| limit | integer (int32) | да | Количество подгружаемых возвратов. Максимальное значение — 500. |
| last_id | integer (int64) |  | Идентификатор последнего подгруженного возврата. |

## Ответы

### 200 — Информация по возвратам

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| returns | array<GetReturnsListResponseReturnsItem> |  | Информация о возвратах. |
| returns[].exemplars | array<GetReturnsListResponseExemplar> |  | Информация об экземплярах. |
| returns[].exemplars | array<GetReturnsListResponseExemplar> |  | Информация об экземплярах. |
| returns[].id | integer (int64) |  | Идентификатор возврата. |
| returns[].company_id | integer (int64) |  | Идентификатор продавца. |
| returns[].return_reason_name | string |  | Причина возврата или отмены. |
| returns[].type | string |  | Тип возврата: `Cancellation` - отмена (до вручения); `FullReturn` - полный отказ при вручении; `PartialReturn` - частичный отказ при вручении; `ClientReturn` - клиентский возврат (после вручения); `Unknown` - технический возврат. |
| returns[].schema | string |  | Схема возврата: `FBS`; `FBO`. |
| returns[].order_id | integer (int64) |  | Идентификатор заказа. |
| returns[].order_number | string |  | Номер заказа. |
| returns[].place.id | integer (int64) |  | Идентификатор склада. |
| returns[].place.name | string |  | Название. |
| returns[].place.address | string |  | Адрес. |
| returns[].target_place.id | integer (int64) |  | Идентификатор склада. |
| returns[].target_place.name | string |  | Название. |
| returns[].target_place.address | string |  | Адрес. |
| returns[].storage.sum | object (seller_returnsv1Money_storage) |  |  |
| returns[].storage.tariffication_first_date | string (date-time) |  | Первый день тарификации за хранение. |
| returns[].storage.tariffication_start_date | string (date-time) |  | Дата старта тарификации за хранение. |
| returns[].storage.arrived_moment | string (date-time) |  | Дата, когда возврат был готов к выдаче. |
| returns[].storage.days | integer (int64) |  | Сколько дней возврат ожидает выдачи продавцу. |
| returns[].storage.utilization_sum | object (seller_returnsv1Money_utilization) (date-time) |  |  |
| returns[].storage.utilization_forecast_date | string |  | Планируемая дата утилизации. |
| returns[].product.sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| returns[].product.offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| returns[].product.name | string |  | Название товара. |
| returns[].product.price | object (seller_returnsv1Money_product) |  |  |
| returns[].product.price_without_commission | object (seller_returnsv1Money_without_commission) |  |  |
| returns[].product.commission_percent | number (double) |  | Процент комиссии. |
| returns[].product.commission | object (seller_returnsv1Money_commission) |  |  |
| returns[].product.quantity | integer (int32) |  | Количество товара. |
| returns[].logistic.technical_return_moment | string (date-time) |  | Дата, когда заказ поставили на технический возврат. |
| returns[].logistic.final_moment | string (date-time) |  | Дата, когда возврат прибыл на фулфилмент или выдан продавцу. |
| returns[].logistic.cancelled_with_compensation_moment | string (date-time) |  | Дата, когда продавцу компенсировали возврат. |
| returns[].logistic.return_date | string (date-time) |  | Дата, когда покупатель вернул товар. |
| returns[].logistic.barcode | string |  | Штрихкод этикетки возврата. |
| returns[].visual.status | object (GetReturnsListResponseVisualStatus) |  |  |
| returns[].visual.change_moment | string (date-time) |  | Дата изменения статуса возврата. |
| returns[].additional_info.is_opened | boolean |  | `true`, если возврат вскрыт. |
| returns[].additional_info.is_super_econom | boolean |  | `true`, если возврат относится к товарам «Суперэконом». |
| returns[].source_id | integer (int64) |  | Предыдущий идентификатор возврата. |
| returns[].posting_number | string |  | Номер отправления. |
| returns[].clearing_id | integer (int64) |  | Штрихкод изначального отправления. |
| returns[].return_clearing_id | integer (int64) |  | Возвратный штрихкод изначального отправления. |
| returns[].compensation_status.status | object (GetReturnsListResponseCompensationStatus) |  |  |
| returns[].compensation_status.change_moment | string (date-time) |  | Дата изменения статуса компенсации. |
| returns[].courier_delivery.failed_attempts | integer (int32) |  | Количество неудачных попыток доставки. |
| returns[].courier_delivery.total_attempts | integer (int32) |  | Количество попыток доставки. |
| has_next | boolean |  | `true`, если у продавца есть другие возвраты. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
