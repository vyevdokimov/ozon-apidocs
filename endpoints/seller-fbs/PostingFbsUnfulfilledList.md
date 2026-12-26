---
spec: seller
path: /v4/posting/fbs/unfulfilled/list
method: POST
operation_id: PostingFbsUnfulfilledList
tags: [FBS]
deprecated: false
---

# POST /v4/posting/fbs/unfulfilled/list

**operationId:** `PostingFbsUnfulfilledList`  
**Теги:** FBS  
**Статус:** актуален

**Получить список необработанных отправлений**

Возвращает список необработанных отправлений за указанный период времени — он должен быть не больше одного года. Возможные статусы отправлений: - `awaiting_registration` — ожидает регистрации; - `acceptance_in_progress` — идёт приёмка; - `awaiting_approve` — ожидает подтверждения; - `awaiting_packaging` — ожидает упаковки; - `awaiting_deliver` — ожидает отгрузки; - `arbitration` — арбитраж; - `client_arbitration` — клиентский арбитраж доставки; - `delivering` — доставляется; - `driver_pickup` — у водителя; - `cancelled` — отменено; - `not_accepted` — не принято на сортировочном центре. Чтобы …

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `posting.v4.PostingFbsUnfulfilledListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.cutoff_from | string (date-time) |  | Время, до которого продавцу нужно собрать заказ. Начало периода. |
| filter.cutoff_to | string (date-time) |  | Время, до которого продавцу нужно собрать заказ. Конец периода. |
| filter.delivering_date_from | string (date-time) |  | Минимальная дата передачи отправления в доставку. |
| filter.delivering_date_to | string (date-time) |  | Максимальная дата передачи отправления в доставку. |
| filter.delivery_method_ids | array<string> |  | Идентификатор способа доставки. Можно получить с помощью метода [/v1/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodList). |
| filter.last_changed_status_date.from | string (date-time) |  | Дата начала периода. |
| filter.last_changed_status_date.to | string (date-time) |  | Дата окончания периода. |
| filter.provider_ids | array<string> |  | Идентификатор службы доставки. Можно получить с помощью метода [/v1/delivery-method/list](#operation/WarehouseAPI_DeliveryMethodList). |
| filter.statuses | array<string> |  | Статус отправления: - `acceptance_in_progress` — идёт приёмка; - `awaiting_approve` — ожидает подтверждения; - `awaiting_packaging` — ожидает упаковки; - `awaiting_registration` — ожидает регистрации; - `awaiting_deliver` — ожидает отгрузки; - `arbitration` — арбитраж; - `client_arbitration` — клиентский арбитраж доставки; - `delivering` — доставляется; - `driver_pickup` — у водителя; - `not_accepted` — не принято на сортировочном центре. |
| filter.warehouse_ids | array<string> |  | Идентификатор склада. Можно получить с помощью метода [/v1/warehouse/list](#operation/WarehouseAPI_WarehouseList). |
| limit | integer (int64) |  | Количество значений в ответе. |
| sort_dir | object (posting.v4.PostingFbsUnfulfilledListRequest.SortDir.Enum) |  |  |
| translit | boolean |  | `true`, чтобы включить транслитерацию адреса из кириллицы в латиницу. |
| with.analytics_data | boolean |  | `true`, чтобы добавить в ответ данные аналитики. |
| with.barcodes | boolean |  | `true`, чтобы добавить в ответ штрихкоды отправления. |
| with.financial_data | boolean |  | `true`, чтобы добавить в ответ финансовые данные. |
| with.legal_info | boolean |  | `true`, чтобы добавить в ответ юридическую информацию. |

## Ответы

### 200 — Список необработанных отправлений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| count | integer (int64) |  | Количество отправлений в ответе. |
| cursor | string |  | Указатель для выборки следующих данных. |
| has_next | boolean |  | `true`, если в ответе вернулись не все отправления. |
| postings | array<posting.v4.PostingFbsUnfulfilledListResponse.Postings> |  | Список отправлений. |
| postings[].addressee.name | string |  | Имя получателя. |
| postings[].analytics_data.city | string |  | Город доставки. Только для отправлений rFBS и продавцов из СНГ. |
| postings[].analytics_data.client_delivery_date_begin | string (date-time) |  | Дата и время начала доставки. Только для отправлений, оформленных через [Ozon Доставку](#tag/OzonLogistics). |
| postings[].analytics_data.client_delivery_date_end | string (date-time) |  | Ожидаемая дата, до которой заказ будет доставлен. Только для отправлений, оформленных через [Ozon Доставку](#tag/OzonLogistics). |
| postings[].analytics_data.delivery_date_begin | string (date-time) |  | Дата и время начала доставки. |
| postings[].analytics_data.delivery_date_end | string (date-time) |  | Дата и время конца доставки. |
| postings[].analytics_data.delivery_type | string |  | Способ доставки. |
| postings[].analytics_data.is_legal | boolean |  | `true`, если получатель юридическое лицо. |
| postings[].analytics_data.is_premium | boolean |  | `true`, если у получателя есть подписка Premium. |
| postings[].analytics_data.payment_type_group_name | string |  | Способ оплаты: - `картой онлайн`; - `карта Ozon Банка`; - `автосписание с карты Ozon Банка при выдаче`; - `сохранённой картой при получении`; - `Система Быстрых Платежей`; - `Ozon Рассрочка`; - `оплата на расчётный счёт`; - `SberPay`; - `предоплата на стороне внешнего продавца`. |
| postings[].analytics_data.region | string |  | Регион доставки. Только для отправлений rFBS. |
| postings[].analytics_data.tpl_provider | string |  | Служба доставки. |
| postings[].analytics_data.tpl_provider_id | integer (int64) |  | Идентификатор службы доставки. |
| postings[].analytics_data.warehouse | string |  | Название склада отправки заказа. |
| postings[].analytics_data.warehouse_id | integer (int64) |  | Идентификатор склада. |
| postings[].available_actions | array<string> |  | Доступные действия и информация об отправлении: - `arbitration` — открыть спор; - `awaiting_delivery` — перевести в статус «Ожидает отгрузки»; - `can_create_chat` — начать чат с покупателем; - `cancel` — отменить отправление; - `click_track_number` — просмотреть по трек-номеру историю изменения статусов в личном кабинете; - `customer_phone_available` — телефон покупателя; - `has_weight_products` — весовые товары в отправлении; - `hide_region_and_city` — скрыть регион и город покупателя в отчёте; - `invoice_get` — получить информацию из счёта-фактуры; - `invoice_send` — создать счёт-фактуру; -… |
| postings[].barcodes.lower_barcode | string |  | Нижний штрихкод на маркировке отправления. |
| postings[].barcodes.upper_barcode | string |  | Верхний штрихкод на маркировке отправления. |
| postings[].cancellation.affect_cancellation_rating | boolean |  | `true`, если отмена влияет на рейтинг продавца. |
| postings[].cancellation.cancel_reason | string |  | Причина отмены. |
| postings[].cancellation.cancel_reason_id | integer (int64) |  | Идентификатор причины отмены отправления. |
| postings[].cancellation.cancellation_initiator | string |  | Инициатор отмены: - `Продавец`, - `Клиент`, - `Покупатель`, - `Ozon`, - `Система`, - `Служба доставки`. |
| postings[].cancellation.cancellation_type | string |  | Тип отмены: - `seller` — отменено продавцом; - `client` или `customer` — отменено покупателем; - `ozon` — отменено Ozon; - `system` — отменено системой; - `delivery` — отменено службой доставки. |
| postings[].cancellation.cancelled_after_ship | boolean |  | `true`, если отмена произошла после сборки отправления. |
| postings[].customer.address | object (posting.v4.PostingFbsUnfulfilledListResponse.Postings.Customer.Address) |  |  |
| postings[].customer.customer_email | string |  | Электронная почта покупателя. |
| postings[].customer.customer_id | integer (int64) |  | Идентификатор покупателя. |
| postings[].customer.name | string |  | Имя покупателя. |
| postings[].customer.phone | string |  | Подменный контактный телефон покупателя. |
| postings[].container.cargo_type | object (posting.v4.PostingFbsUnfulfilledListResponse.Postings.Container.CargoType.Enum) |  | Тип грузоместа. |
| postings[].container.container_date | string |  | Дата создания грузоместа в часовом поясе склада. |
| postings[].container.container_id | integer (int64) |  | Идентификатор грузоместа. |
| postings[].container.container_number | integer (int32) |  | Порядковый номер грузоместа. |
| postings[].container_sort_type | string |  | Тип сортировки грузоместа: - `SORT` — сортируемый; - `NON-SORT` — несортируемый. |
| postings[].delivering_date | string (date-time) |  | Дата передачи отправления в доставку. |
| postings[].delivery_method.id | integer (int64) |  | Идентификатор способа доставки. |
| postings[].delivery_method.name | string |  | Название способа доставки. |
| postings[].delivery_method.tpl_provider | string |  | Служба доставки. |
| postings[].delivery_method.tpl_provider_id | integer (int64) |  | Идентификатор службы доставки. |
| postings[].delivery_method.warehouse | string |  | Название склада. |
| postings[].delivery_method.warehouse_id | integer (int64) |  | Идентификатор склада. |
| postings[].delivery_schema | string |  | Схема доставки: - `SDS` — идентификатор единого SKU; - `FBO` — идентификатор товара, который продаётся со склада Ozon; - `FBS` — идентификатор товара, который продаётся со склада FBS; - `Crossborder` — идентификатор товара, который продаётся из-за границы. |
| postings[].destination_place_id | integer (int64) |  | Идентификатор места назначения. |
| postings[].destination_place_name | string |  | Название места назначения. |
| postings[].external_order.is_external | boolean |  | `true`, если заказ с внешней платформы. |
| postings[].external_order.platform_name | string |  | Название платформы, с которой сделали заказ. |
| postings[].financial_data.cluster_from | string |  | Код региона, откуда отправляется заказ. |
| postings[].financial_data.cluster_to | string |  | Код региона, куда доставляется заказ. |
| postings[].financial_data.products | array<posting.v4.PostingFbsUnfulfilledListResponse.Postings.FinancialData.Products> |  | Список товаров в заказе. |
| postings[].in_process_at | string (date-time) |  | Дата и время начала обработки отправления. |
| postings[].integration_type_flow | string |  | Процесс обработки отправления: - `ozon` — доставка силами Ozon; - `aggregator` — доставка внешней службой, Ozon регистрирует заказ; - `non_integrated` — доставка силами продавца; - `3pl_tracking` — доставка внешней службой, продавец регистрирует заказ; - `hybrid` — гибридная интеграция; - `hybrid_aggregator` — гибридная интеграция с доставкой внешней службой, Ozon регистрирует заказ; - `hybrid_non_integrated` — гибридная интеграция с доставкой силами продавца; - `hybrid_3pl_tracking` — гибридная интеграция с доставкой внешней службой, продавец регистрирует заказ; - `click_and_collect` — брони… |
| postings[].is_click_and_collect | boolean |  | `true`, если отправление доставляется методом «Самовывоз из магазина». |
| postings[].is_express | boolean |  | `true`, если использовалась быстрая доставка Ozon Express. |
| postings[].is_multibox | boolean |  | Признак, что в отправлении есть многокоробочный товар и нужно передать количество коробок для него: - `true` — до сборки передайте количество коробок через метод [/v3/posting/multiboxqty/set](#operation/PostingAPI_PostingMultiBoxQtySetV3). - `false` — отправление собрано с указанием количества коробок в параметре `multi_box_qty` или в отправлении нет многокоробочного товара. |
| postings[].is_presortable | boolean |  | `true`, если товар пересорт. |
| postings[].legal_info.company_name | string |  | Название компании. |
| postings[].legal_info.inn | string |  | ИНН. |
| postings[].legal_info.kpp | string |  | КПП. |
| postings[].multi_box_qty | integer (int32) |  | Количество коробок, в которые упакован товар. |
| postings[].optional.products_with_possible_mandatory_mark | array<string> |  | Список товаров с возможной маркировкой. |
| postings[].order_id | integer (int64) |  | Идентификатор заказа, к которому относится отправление. |
| postings[].order_number | string |  | Номер заказа, к которому относится отправление. |
| postings[].parent_posting_number | string |  | Номер родительского отправления, в результате разделения которого появилось текущее. |
| postings[].pickup_code_verified_at | string (date-time) |  | Дата и время успешной валидации кода курьера. Проверьте код курьера методом [/v1/posting/fbs/pick-up-code/verify](#operation/PostingAPI_PostingFBSPickupCodeVerify). |
| postings[].posting_number | string |  | Номер отправления. |
| postings[].products | array<posting.v4.PostingFbsUnfulfilledListResponse.Postings.Products> |  | Список товаров в отправлении. |
| postings[].products | array<posting.v4.PostingFbsUnfulfilledListResponse.Postings.Products> |  | Список товаров в отправлении. |
| postings[].prr_option | string |  | Код услуги погрузочно-разгрузочных работ: - `lift` — подъём на лифте; - `stairs` — подъём по лестнице; - `none` — покупатель отказался от услуги, поднимать товары не нужно; - `delivery_default` — доставка включена в стоимость, по условиям оферты нужно доставить товар на этаж. Для КГТ-отправлений с доставкой силами продавца или интегрированной службой. |
| postings[].quantum_id | integer (int64) |  | Идентификатор эконом-товара. |
| postings[].require_blr_traceable_attrs | boolean |  | `true`, если нужно заполнить атрибуты отслеживаемости. |
| postings[].requirements.products_requiring_change_country | array<string> |  | Список идентификаторов товаров (SKU), для которых нужно изменить страну-изготовителя. Чтобы изменить страну-изготовителя, используйте методы [/v2/posting/fbs/product/country/list](#operation/PostingAPI_ListCountryProductFbsPostingV2) и [/v2/posting/fbs/product/country/set](#operation/PostingAPI_SetCountryProductFbsPostingV2). |
| postings[].requirements.products_requiring_country | array<string> |  | Список идентификаторов товаров (SKU), для которых нужно передать информацию о стране-изготовителе. Для сборки отправления передайте информацию о стране-изготовителе для всех перечисленных товаров методом [/v2/posting/fbs/product/country/set](#operation/PostingAPI_SetCountryProductFbsPostingV2). |
| postings[].requirements.products_requiring_gtd | array<string> |  | Список идентификаторов товаров (SKU), для которых нужно передать номера грузовой таможенной декларации (ГТД). До сборки отправления передайте для всех перечисленных товаров номер грузовой таможенной декларации или информацию о том, что номера нет, методом [/v6/fbs/posting/product/exemplar/set](#operation/PostingAPI_FbsPostingProductExemplarSetV6). |
| postings[].requirements.products_requiring_imei | array<string> |  | Список идентификаторов товаров, для которых нужно передать IMEI. |
| postings[].requirements.products_requiring_jw_uin | array<string> |  | Список товаров, для которых нужно передать уникальный идентификационный номер (УИН) ювелирного изделия. До сборки отправления передайте для всех перечисленных товаров УИН методом [/v6/fbs/posting/product/exemplar/set](#operation/PostingAPI_FbsPostingProductExemplarSetV6). |
| postings[].requirements.products_requiring_mandatory_mark | array<string> |  | Список идентификаторов товаров (SKU), для которых нужно передать маркировку «Честный знак». До сборки отправления передайте для всех перечисленных товаров маркировку «Честный знак» методом [/v6/fbs/posting/product/exemplar/set](#operation/PostingAPI_FbsPostingProductExemplarSetV6). |
| postings[].requirements.products_requiring_rnpt | array<string> |  | Список идентификаторов товаров (SKU), для которых нужно передать регистрационный номер партии товара (РНПТ). До сборки отправления передайте для всех перечисленных товаров РНПТ методом [/v6/fbs/posting/product/exemplar/set](#operation/PostingAPI_FbsPostingProductExemplarSetV6). |
| postings[].requirements.products_requiring_weight | array<string> |  | Список товаров, для которых нужно передать вес. |
| postings[].scanit | string |  | Штрихкод ScanIt товара. |
| postings[].shipment_date | string (date-time) |  | Дата и время, до которой нужно собрать отправление. Показываем рекомендованное время отгрузки. По истечении этого времени начнёт применяться новый тариф, информацию о нём получите в поле `tariffication`. |
| postings[].shipment_date_without_delay | string (date-time) |  | Дата и время отгрузки без просрочки. |
| postings[].sorting_center.code | string |  | Код сортировочного центра. |
| postings[].sorting_center.name | string |  | Название сортировочного центра. |
| postings[].status | string |  | Статус отправления: - `acceptance_in_progress` — идёт приёмка; - `arbitration` — арбитраж; - `awaiting_approve` — ожидает подтверждения; - `awaiting_deliver` — ожидает отгрузки; - `awaiting_packaging` — ожидает упаковки; - `awaiting_registration` — ожидает регистрации; - `awaiting_verification` — создано; - `cancelled` — отменено; - `cancelled_from_split_pending` — отменено из-за разделения отправления; - `client_arbitration` — клиентский арбитраж доставки; - `delivering` — доставляется; - `driver_pickup` — у водителя; - `not_accepted` — не принято на сортировочном центре. |
| postings[].substatus | string |  | Подстатус отправления: - `posting_acceptance_in_progress` — идёт приёмка; - `posting_in_arbitration` — арбитраж; - `posting_created` — создано; - `posting_in_carriage` — в перевозке; - `posting_not_in_carriage` — не добавлено в перевозку; - `posting_registered` — зарегистрировано; - `posting_transferring_to_delivery`, если `status=awaiting_deliver` — передаётся в доставку; - `posting_awaiting_passport_data` — ожидает паспортных данных; - `posting_created` — создано; - `posting_awaiting_registration` — ожидает регистрации; - `posting_registration_error` — ошибка регистрации; - `posting_transfe… |
| postings[].tariffication.current_tariff_charge | object (money.Money.Current_tariff_charge) |  |  |
| postings[].tariffication.current_tariff_min_charge | object (money.Money.Current_tariff_min_charge) |  |  |
| postings[].tariffication.current_tariff_rate | number (double) |  | Процент тарификации. |
| postings[].tariffication.current_tariff_type | string |  | Тип тарификации — скидка или надбавка. |
| postings[].tariffication.next_tariff_charge | object (money.Money.Next_tariff_charge) |  |  |
| postings[].tariffication.next_tariff_min_charge | object (money.Money.Next_tariff_min_charge) |  |  |
| postings[].tariffication.next_tariff_rate | number (double) |  | Процент, по которому будет тарифицироваться отправление через время из параметра `next_tariff_starts_at`. |
| postings[].tariffication.next_tariff_starts_at | string (date-time) |  | Дата и время, когда начнёт применяться новый тариф. |
| postings[].tariffication.next_tariff_type | string |  | Тип тарификации через время из параметра `next_tariff_starts_at` — скидка или надбавка. |
| postings[].tariffication_fact.defect_types | array<string> |  | Типы дефектов отправления, за которые начислили штраф. |
| postings[].tariffication_fact.extra_discount_rate | number (double), nullable |  | Дополнительная скидка за раннюю отгрузку в процентах. Если `null`, дополнительной скидки нет. |
| postings[].tariffication_fact.min_comission | object (money.Money.Min_comission) |  |  |
| postings[].tariffication_fact.tariff_rate | number (double) |  | Процент тарификации. |
| postings[].tariffication_fact.tariff_type | string |  | Тип тарификации. |
| postings[].tariffication_steps | array<posting.v4.PostingFbsUnfulfilledListResponse.Postings.TarifficationStep> |  | Этапы тарификации. |
| postings[].tariffication_steps | array<posting.v4.PostingFbsUnfulfilledListResponse.Postings.TarifficationStep> |  | Этапы тарификации. |
| postings[].tariffication_tariffs.base_tariff | object (posting.v3.FbsPostingDetail.TarifficationTariffs.TarifficationBaseTariff) |  |  |
| postings[].tariffication_tariffs.extra_discount | object (posting.v3.FbsPostingDetail.TarifficationTariffs.TarifficationExtraDiscount) |  |  |
| postings[].tpl_integration_type | string |  | Тип интеграции со службой доставки: - `ozon` — доставка службой Ozon; - `3pl_tracking` — доставка интегрированной службой; - `non_integrated` — доставка сторонней службой; - `aggregator` — доставка через партнёрскую доставку Ozon; - `hybryd` — схема доставки Почты России. |
| postings[].tracking_number | string |  | Трек-номер отправления. |
| postings[].volume_weight | number (double) |  | Объёмный вес товара. |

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
