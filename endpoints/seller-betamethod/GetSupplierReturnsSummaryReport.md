---
spec: seller
path: /v1/removal/from-stock/list
method: POST
operation_id: GetSupplierReturnsSummaryReport
tags: [BetaMethod]
deprecated: false
---

# POST /v1/removal/from-stock/list

**operationId:** `GetSupplierReturnsSummaryReport`  
**Теги:** BetaMethod  
**Статус:** актуален

**Отчёт по вывозу и утилизации со стока FBO**

Метод соответствует разделу [**FBO → Вывоз и утилизация**](https://seller.ozon.ru/app/fbo-operations/returns) в личном кабинете. Вы можете оставить обратную связь по этому методу в комментариях к [обсуждению](https://dev.ozon.ru/community/1608-Novye-metody-po-vyvozu-i-utilizatsii) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1GetSupplierReturnsSummaryReportRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| date_from | string | да | Дата начала отчётного периода в формате `YYYY-MM-DD`. |
| date_to | string | да | Дата окончания отчётного периода в формате `YYYY-MM-DD`. |
| last_id | string |  | Идентификатор последнего значения на странице. Чтобы получить следующие значения, укажите `last_id` из ответа предыдущего запроса. |
| limit | integer (int32) | да | Количество элементов в ответе. |

## Ответы

### 200 — Отчёт по вывозу и утилизации со стока FBO

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| last_id | string |  | Идентификатор последнего значения на странице. |
| returns_summary_report_rows | array<v1GetSupplierReturnsSummaryReportResponseRow> |  | Информация о товарах. |
| returns_summary_report_rows[].barcode | string |  | Штрихкод товара. |
| returns_summary_report_rows[].box_barcode | string |  | Штрихкод коробки. |
| returns_summary_report_rows[].box_height | number (double) |  | Высота коробки в метрах. |
| returns_summary_report_rows[].box_id | integer (int64) |  | Идентификатор коробки. |
| returns_summary_report_rows[].box_length | number (double) |  | Длина коробки в метрах. |
| returns_summary_report_rows[].box_state | string |  | Статус коробки: - `доступно к вывозу`; - `уже в заявке на вывоз`; - `подготовка к вывозу`; - `потеряна`; - `в пути`; - `компенсировано продавцу`; - `утилизирована`; - `собрано`; - `на СЦ`; - `у курьера`; - `неудачная попытка доставки`; - `получена`; - `отменено`; - `в процессе утилизации`; - `в пункте выдачи`; - `расформирована`. |
| returns_summary_report_rows[].box_volume | number (double) |  | Объём коробки в литрах. |
| returns_summary_report_rows[].box_weight | number (double) |  | Вес коробки в килограммах. |
| returns_summary_report_rows[].box_width | number (double) |  | Ширина коробки в метрах. |
| returns_summary_report_rows[].clearing_warehouse_name | string |  | Склад, на котором подготовили товары для вывоза. |
| returns_summary_report_rows[].delivery_date | string |  | Дата доставки товара в ПВЗ, СЦ или курьером. |
| returns_summary_report_rows[].delivery_type | string |  | Способ вывоза: - `самовывоз`; - `ПВЗ`; - `СЦ`; - `курьерская доставка`. |
| returns_summary_report_rows[].destination_warehouse_address | string |  | Адрес склада назначения. |
| returns_summary_report_rows[].destination_warehouse_name | string |  | Название склада назначения. |
| returns_summary_report_rows[].given_out_date | string |  | Дата, когда продавец забрал товары самовывозом со склада Ozon. |
| returns_summary_report_rows[].is_auto_return | boolean |  | Признак, что заявка на вывоз была создана автоматически. [Подробнее об автовывозе в Базе знаний продавца](https://seller-edu.ozon.ru/fbo/vozvraty-utilizaciya-izlishki/vyvoz-tovarov-so-sklada-ozon/avtovyvoz-tovarov-so-sklada-ozon) |
| returns_summary_report_rows[].name | string |  | Название товара. |
| returns_summary_report_rows[].offer_id | string |  | Артикул товара. |
| returns_summary_report_rows[].preliminary_delivery_price | number (double) |  | Предварительная стоимость вывоза товара со склада силами Ozon. |
| returns_summary_report_rows[].quant_count | integer (int32) |  | Количество квантов в заявке на вывоз. |
| returns_summary_report_rows[].quantity_for_return | integer (int32) |  | Количество единиц товара в коробке или заявке на вывоз. |
| returns_summary_report_rows[].return_created_at | string |  | Дата создания заявки на вывоз. |
| returns_summary_report_rows[].return_id | integer (int64) |  | Идентификатор заявки на вывоз. |
| returns_summary_report_rows[].return_state | string |  | Статус заявки на вывоз. Возможные значения для самовывоза со стока: - `создана`; - `собирается на складе`; - `собрана складом`; - `завершена`; - `заполнение данных`; - `утилизирована`. Возможные значения для СЦ, ПВЗ и курьерской доставки со стока: - `создаётся`; - `собирается на складке`; - `передаём в логистику`; - `в пути`; - `завершено`; - `можно забирать часть`; - `можно забирать все`; - `утилизирована`. Возможные значения для вывоза с поставок: - `заполнение данных`; - `подготовка к выдаче`; - `выдача`; - `завершено`; - `отклонено складом`; - `готово к вывозу`; - `утилизировано`; - `обра… |
| returns_summary_report_rows[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| returns_summary_report_rows[].stock_type | string |  | Тип остатков для товаров стока: - `доступно к продаже`; - `маркируемые товары, ожидающие действий`; - `истекает срок годности`; - `брак, доступный к вывозу со стока`. Тип остатков для товаров в коробках: - `брак`; - `опознанные излишки`; - `неопознанные излишки без SKU`. |
| returns_summary_report_rows[].utilization_date | string |  | Дата утилизации. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
