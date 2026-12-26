---
spec: seller
path: /v3/posting/fbs/get
method: POST
operation_id: PostingAPI_GetFbsPostingV3
tags: [FBS]
deprecated: false
---

# POST /v3/posting/fbs/get

**operationId:** `PostingAPI_GetFbsPostingV3`  
**Теги:** FBS  
**Статус:** актуален

**Получить информацию об отправлении по идентификатору**

Чтобы получать актуальную дату отгрузки, регулярно обновляйте информацию об отправлениях или подключите [пуш-уведомления](#tag/push_start).

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `postingv3GetFbsPostingRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Идентификатор отправления. |
| with.analytics_data | boolean |  | Добавить в ответ данные аналитики. |
| with.barcodes | boolean |  | Добавить в ответ штрихкоды отправления. |
| with.financial_data | boolean |  | Добавить в ответ финансовые данные. |
| with.legal_info | boolean |  | Добавить в ответ юридическую информацию. |
| with.product_exemplars | boolean |  | Добавить в ответ данные о продуктах и их экземплярах. |
| with.related_postings | boolean |  | Добавить в ответ номера связанных отправлений. Связанные отправления — те, на которые было разделено родительское отправление при сборке. |
| with.translit | boolean |  | Выполнить транслитерацию возвращаемых значений. |

## Ответы

### 200 — Информация об отправлении

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.additional_data[].key | string |  |  |
| result.additional_data[].value | string |  |  |
| result.addressee.name | string |  | Имя покупателя. |
| result.addressee.phone | string |  | Подменный контактный телефон получателя. [Подробнее о подменных номерах в Базе знаний](https://seller-edu.ozon.ru/rfbs/orders-cancellations/replacement-number) |
| result.addressee.pin | string |  | Добавочный номер телефона получателя, вводится в тональном режиме. Только для отправлений realFBS со службами доставки: - `3pl_tracking` — доставка внешней службой, продавец регистрирует заказ. - `non_integrated` — доставка силами продавца. |
| result.analytics_data.city | string |  | Город доставки. Только для отправлений rFBS и продавцов из СНГ. |
| result.analytics_data.delivery_date_begin | string (date-time) |  | Дата и время начала доставки. |
| result.analytics_data.delivery_date_end | string (date-time) |  | Дата и время конца доставки. |
| result.analytics_data.delivery_type | string |  | Способ доставки. |
| result.analytics_data.is_legal | boolean |  | Признак, что получатель юридическое лицо: - `true` — юридическое лицо, - `false` — физическое лицо. |
| result.analytics_data.is_premium | boolean |  | Наличие подписки Premium. |
| result.analytics_data.payment_type_group_name | string |  | Способ оплаты: - `картой онлайн`, - `карта Ozon Банка`, - `автосписание с карты Ozon Банка при выдаче`, - `сохранённой картой при получении`, - `Система Быстрых Платежей`, - `Ozon Рассрочка`, - `оплата на расчётный счёт`, - `SberPay`, - `предоплата на стороне внешнего продавца`. |
| result.analytics_data.region | string |  | Регион доставки. Только для отправлений rFBS. |
| result.analytics_data.tpl_provider | string |  | Служба доставки. |
| result.analytics_data.tpl_provider_id | integer (int64) |  | Идентификатор службы доставки. |
| result.analytics_data.warehouse | string |  | Название склада отправки заказа. |
| result.analytics_data.warehouse_id | integer (int64) |  | Идентификатор склада. |
| result.analytics_data.client_delivery_date_begin | string (date-time) |  | Дата и время начала доставки. Только для отправлений, оформленных через [Ozon Доставку](#tag/OzonLogistics). |
| result.analytics_data.client_delivery_date_end | string (date-time) |  | Ожидаемая дата, до которой заказ будет доставлен. Только для отправлений, оформленных через [Ozon Доставку](#tag/OzonLogistics). |
| result.available_actions | array<string> |  | Доступные действия и информация об отправлении: - `arbitration` — открыть спор; - `awaiting_delivery` — перевести в статус «Ожидает отгрузки»; - `can_create_chat` — начать чат с покупателем; - `cancel` — отменить отправление; - `click_track_number` — просмотреть по трек-номеру историю изменения статусов в личном кабинете; - `customer_phone_available` — телефон покупателя; - `has_weight_products` — весовые товары в отправлении; - `hide_region_and_city` — скрыть регион и город покупателя в отчёте; - `invoice_get` — получить информацию из счёта-фактуры; - `invoice_send` — создать счёт-фактуру; -… |
| result.barcodes.lower_barcode | string |  | Нижний штрихкод на маркировке отправления. |
| result.barcodes.upper_barcode | string |  | Верхний штрихкод на маркировке отправления. |
| result.cancellation.affect_cancellation_rating | boolean |  | Если отмена влияет на рейтинг продавца — `true`. |
| result.cancellation.cancel_reason | string |  | Причина отмены. |
| result.cancellation.cancel_reason_id | integer (int64) |  | Идентификатор причины отмены отправления. |
| result.cancellation.cancellation_initiator | string |  | Инициатор отмены: - `Продавец`, - `Клиент` или `покупатель`, - `Ozon`, - `Система`, - `Служба доставки`. |
| result.cancellation.cancellation_type | string |  | Тип отмены отправления: - `seller` — отменено продавцом; - `client` или `customer` — отменено покупателем; - `ozon` — отменено Ozon; - `system` — отменено системой; - `delivery` — отменено службой доставки. |
| result.cancellation.cancelled_after_ship | boolean |  | Если отмена произошла после сборки отправления — `true`. |
| result.courier.car_model | string |  | Модель автомобиля. |
| result.courier.car_number | string |  | Номер автомобиля. |
| result.courier.name | string |  | Полное имя курьера. |
| result.courier.phone | string |  | Телефон курьера. Всегда возвращает пустую строку `""`. |
| result.customer.address.address_tail | string |  | Адрес в текстовом формате. |
| result.customer.address.city | string |  | Город доставки. |
| result.customer.address.comment | string |  | Комментарий к заказу. |
| result.customer.address.country | string |  | Страна доставки. |
| result.customer.address.district | string |  | Район доставки. |
| result.customer.address.latitude | number (double) |  | Широта. |
| result.customer.address.longitude | number (double) |  | Долгота. |
| result.customer.address.provider_pvz_code | string |  | Код пункта выдачи заказов 3PL провайдера. |
| result.customer.address.pvz_code | integer (int64) |  | Код пункта выдачи заказов. |
| result.customer.address.region | string |  | Регион доставки. |
| result.customer.address.zip_code | string |  | Почтовый индекс получателя. |
| result.customer.customer_id | integer (int64) |  | Идентификатор покупателя. |
| result.customer.name | string |  | Имя покупателя. |
| result.customer.phone | string |  | Подменный контактный телефон покупателя. [Подробнее о подменных номерах в Базе знаний](https://seller-edu.ozon.ru/rfbs/orders-cancellations/replacement-number) |
| result.container.cargo_type | object (posting.v3.FbsPosting.Container.CargoType.Enum) |  | Тип грузоместа. |
| result.container.container_date | string |  | Дата создания грузоместа в часовом поясе склада. |
| result.container.container_id | integer (int64) |  | Идентификатор грузоместа. |
| result.container.container_number | integer (int32) |  | Порядковый номер грузоместа. |
| result.container_sort_type | string |  | Тип сортировки грузоместа: - `SORT` — сортируемый; - `NON-SORT` — несортируемый. |
| result.delivering_date | string (date-time) |  | Дата передачи отправления в доставку. |
| result.delivery_method.id | integer (int64) |  | Идентификатор способа доставки. |
| result.delivery_method.name | string |  | Название способа доставки. |
| result.delivery_method.tpl_provider | string |  | Служба доставки. |
| result.delivery_method.tpl_provider_id | integer (int64) |  | Идентификатор службы доставки. |
| result.delivery_method.warehouse | string |  | Название склада. |
| result.delivery_method.warehouse_id | integer (int64) |  | Идентификатор склада. |
| result.delivery_price | string |  | Стоимость доставки. |
| result.external_order.is_external | boolean |  | `true`, если заказ с внешней платформы. |
| result.external_order.platform_name | string |  | Название платформы, с которой сделали заказ. |
| result.fact_delivery_date | string (date-time) |  | Дата фактической передачи отправления в доставку. |
| result.financial_data.cluster_from | string |  | Код региона, откуда отправляется заказ. |
| result.financial_data.cluster_to | string |  | Код региона, куда доставляется заказ. |
| result.financial_data.products | array<PostingFinancialDataProduct> |  | Список товаров в заказе. |
| result.financial_data.products | array<PostingFinancialDataProduct> |  | Список товаров в заказе. |
| result.in_process_at | string (date-time) |  | Дата и время начала обработки отправления. |
| result.integration_type_flow | string |  | Процесс обработки отправления: - `ozon` — доставка силами Ozon; - `aggregator` — доставка внешней службой, Ozon регистрирует заказ; - `non_integrated` — доставка силами продавца; - `3pl_tracking` — доставка внешней службой, продавец регистрирует заказ; - `hybrid` — гибридная интеграция; - `hybrid_aggregator` — гибридная интеграция с доставкой внешней службой, Ozon регистрирует заказ; - `hybrid_non_integrated` — гибридная интеграция с доставкой силами продавца; - `hybrid_3pl_tracking` — гибридная интеграция с доставкой внешней службой, продавец регистрирует заказ; - `click_and_collect` — брони… |
| result.is_express | boolean |  | Если использовалась быстрая доставка Ozon Express — `true`. |
| result.is_multibox | boolean |  | Признак, что в отправлении есть многокоробочный товар и нужно передать количество коробок для него: - `true` — до сборки передайте количество коробок через метод [/v3/posting/multiboxqty/set](#operation/PostingAPI_PostingMultiBoxQtySetV3). - `false` — отправление собрано с указанием количества коробок в параметре `multi_box_qty` или в отправлении нет многокоробочного товара. |
| result.legal_info.company_name | string |  | Название компании. |
| result.legal_info.inn | string |  | ИНН. |
| result.legal_info.kpp | string |  | КПП. |
| result.multi_box_qty | integer (int32) |  | Количество коробок, в которые упакован товар. |
| result.optional.products_with_possible_mandatory_mark | array<string> |  | Список товаров с возможной маркировкой. |
| result.order_id | integer (int64) |  | Идентификатор заказа, к которому относится отправление. |
| result.order_number | string |  | Номер заказа, к которому относится отправление. |
| result.parent_posting_number | string |  | Номер родительского отправления, в результате разделения которого появилось текущее. |
| result.pickup_code_verified_at | string (date-time) |  | Дата и время успешной валидации кода курьера. Чтобы проверить код курьера, воспользуйтесь методом [/v1/posting/fbs/pick-up-code/verify](#operation/PostingAPI_PostingFBSPickupCodeVerify). |
| result.posting_number | string |  | Номер отправления. |
| result.product_exemplars.products | array<v3FbsPostingExemplarProductV3> |  | Информация по продуктам. |
| result.product_exemplars.products | array<v3FbsPostingExemplarProductV3> |  | Информация по продуктам. |
| result.products | array<v3PostingProductDetail> |  | Массив товаров в отправлении. |
| result.products[].dimensions | object (v3Dimensions) |  |  |
| result.products[].mandatory_mark | array<string> |  | Обязательная маркировка товара. |
| result.products[].name | string |  | Название. |
| result.products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| result.products[].price | string |  | Цена товара с учётом скидок — это значение показывается на карточке товара. |
| result.products[].jw_uin | array of strings |  | Уникальный идентификационный номер (УИН) ювелирного изделия. |
| result.products[].currency_code | string |  | Валюта ваших цен. Совпадает с валютой, которая установлена в настройках личного кабинета. Возможные значения: - `RUB` — российский рубль, - `BYN` — белорусский рубль, - `KZT` — тенге, - `EUR` — евро, - `USD` — доллар США, - `CNY` — юань. |
| result.products[].is_blr_traceable | boolean |  | Признак прослеживаемости товара. |
| result.products[].is_marketplace_buyout | boolean |  | `true`, если Ozon выкупил товар. [Подробнее о выкупе товаров в Базе знаний продавца](https://seller-edu.ozon.ru/commissions-tariffs/commissions-tariffs-ozon/prodaji-tovarov-v-eaes-i-drugie-strany#какие-товары-выкупает-ozon) |
| result.products[].quantity | integer (int32) |  | Количество товара. |
| result.products[].sealing_allowed | boolean |  | `true`, если товар можно опломбировать. |
| result.products[].sku | integer (int64) |  | Идентификатор товара на Ozon. |
| result.products[].is_weight_needed | boolean |  | `true`, если товар весовой. |
| result.products[].weight_max | number (float) |  | Максимальный вес экземпляра. |
| result.products[].weight_min | number (float) |  | Минимальный вес экземпляра. |
| result.products[].has_imei | boolean |  | Признак наличия IMEI. Если IMEI есть — `true`. |
| result.provider_status | string |  | Статус службы доставки. |
| result.prr_option.code | string |  | Код услуги погрузочно-разгрузочных работ: - `lift` — подъём на лифте. - `stairs` — подъём по лестнице. - `none` — покупатель отказался от услуги, поднимать товары не нужно. - `delivery_default` — доставка включена в стоимость, по условиям оферты нужно доставить товар на этаж. |
| result.prr_option.price | string |  | Стоимость услуги, которую Ozon компенсирует продавцу. |
| result.prr_option.currency_code | string |  | Валюта. |
| result.prr_option.floor | string |  | Этаж, на который нужно поднять товар. |
| result.related_postings.related_posting_numbers | array<string> |  | Список номеров связанных отправлений. |
| result.related_weight_postings | array<string> |  | Список номеров связанных весовых отправлений. |
| result.require_blr_traceable_attrs | boolean |  | `true`, если нужно заполнить атрибуты прослеживаемости. |
| result.requirements.products_requiring_change_country | array<string> |  | Список идентификаторов товаров (SKU), для которых нужно изменить страну-изготовитель. Чтобы изменить страну-изготовитель, используйте методы [/v2/posting/fbs/product/country/list](#operation/PostingAPI_ListCountryProductFbsPostingV2) и [/v2/posting/fbs/product/country/set](#operation/PostingAPI_SetCountryProductFbsPostingV2). |
| result.requirements.products_requiring_gtd | array<string> |  | Список идентификаторов товаров (SKU), для которых нужно передать номера таможенной декларации (ГТД). До сборки отправления передайте для всех перечисленных товаров номер таможенной декларации или информацию о том, что номера нет, методом [/v6/fbs/posting/product/exemplar/set](#operation/PostingAPI_FbsPostingProductExemplarSetV6). |
| result.requirements.products_requiring_country | array<string> |  | Список идентификаторов товаров (SKU), для которых нужно передать информацию о стране-изготовителе. Для сборки отправления передайте информацию о стране-изготовителе для всех перечисленных товаров с помощью метода [/v2/posting/fbs/product/country/set](#operation/PostingAPI_SetCountryProductFbsPostingV2). |
| result.requirements.products_requiring_mandatory_mark | array<string> |  | Список идентификаторов товаров (SKU), для которых нужно передать маркировку «Честный ЗНАК». До сборки отправления передайте для всех перечисленных товаров маркировку «Честный ЗНАК» методом [/v6/fbs/posting/product/exemplar/set](#operation/PostingAPI_FbsPostingProductExemplarSetV6). |
| result.requirements.products_requiring_jw_uin | array<string> |  | Список товаров, для которых нужно передать уникальный идентификационный номер (УИН) ювелирного изделия. До сборки отправления передайте для всех перечисленных товаров уникальный идентификационный номер (УИН) методом [/v6/fbs/posting/product/exemplar/set](#operation/PostingAPI_FbsPostingProductExemplarSetV6). |
| result.requirements.products_requiring_rnpt | array<string> |  | Список идентификаторов товаров (SKU), для которых нужно передать регистрационный номер партии товара (РНПТ). До сборки отправления передайте для всех перечисленных товаров регистрационный номер партии товара (РНПТ) методом [/v6/fbs/posting/product/exemplar/set](#operation/PostingAPI_FbsPostingProductExemplarSetV6). |
| result.requirements.products_requiring_weight | array<string> |  | Список товаров, для которых нужно передать вес. |
| result.requirements.products_requiring_imei | array<string> |  | Список идентификаторов товаров, для которых нужно передать IMEI. |
| result.scanit | string |  | Штрихкод ScanIt товара. |
| result.shipment_date | string (date-time) |  | Дата и время, до которой необходимо собрать отправление. Показываем рекомендованное время отгрузки. По истечении этого времени начнёт применяться новый тариф, информацию о нём уточняйте в поле `tariffication`. |
| result.shipment_date_without_delay | string (date-time) |  | Дата и время отгрузки без просрочки. |
| result.sorting_center.code | string |  | Код сортировочного центра. |
| result.sorting_center.name | string |  | Название сортировочного центра. |
| result.status | string |  | Статус отправления: - `acceptance_in_progress` — идёт приёмка, - `arbitration` — арбитраж, - `awaiting_approve` — ожидает подтверждения, - `awaiting_deliver` — ожидает отгрузки, - `awaiting_packaging` — ожидает упаковки, - `awaiting_registration` — ожидает регистрации, - `awaiting_verification` — создано, - `cancelled` — отменено, - `cancelled_from_split_pending` — отменён из-за разделения отправления, - `client_arbitration` — клиентский арбитраж доставки, - `delivered` — доставлено, - `delivering` — доставляется, - `driver_pickup` — у водителя, - `not_accepted` — не принят на сортировочном ц… |
| result.substatus | string |  | Подстатус отправления: - `posting_acceptance_in_progress` — идёт приёмка, - `posting_in_arbitration` — арбитраж, - `posting_created` — создано, - `posting_in_carriage` — в перевозке, - `posting_not_in_carriage` — не добавлено в перевозку, - `posting_registered` — зарегистрировано, - `posting_transferring_to_delivery` (`status=awaiting_deliver`) — передаётся в доставку, - `posting_awaiting_passport_data` — ожидает паспортных данных, - `posting_created` — создано, - `posting_awaiting_registration` — ожидает регистрации, - `posting_registration_error` — ошибка регистрации, - `posting_transferrin… |
| result.previous_substatus | string |  | Предыдущий подстатус отправления. Возможные значения: - `posting_acceptance_in_progress` — идёт приёмка, - `posting_in_arbitration` — арбитраж, - `posting_created` — создано, - `posting_in_carriage` — в перевозке, - `posting_not_in_carriage` — не добавлено в перевозку, - `posting_registered` — зарегистрировано, - `posting_transferring_to_delivery` (`status=awaiting_deliver`) — передаётся в доставку, - `posting_awaiting_passport_data` — ожидает паспортных данных, - `posting_created` — создано, - `posting_awaiting_registration` — ожидает регистрации, - `posting_registration_error` — ошибка реги… |
| result.tpl_integration_type | string |  | Тип интеграции со службой доставки: - `ozon` — доставка через Ozon логистику. - `aggregator` — доставка внешней службой, Ozon регистрирует заказ. - `3pl_tracking` — доставка внешней службой, продавец регистрирует заказ. - `non_integrated` — доставка силами продавца. |
| result.tracking_number | string |  | Трек-номер отправления. |
| result.tariffication.current_tariff_rate | number (double) |  | Текущий процент тарификации. |
| result.tariffication.current_tariff_type | string |  | Текущий тип тарификации — скидка или надбавка. |
| result.tariffication.current_tariff_charge | string |  | Текущая сумма скидки или надбавки. |
| result.tariffication.current_tariff_charge_currency_code | string |  | Валюта суммы. |
| result.tariffication.next_tariff_rate | number (double) |  | Процент, по которому будет тарифицироваться отправление через указанное в параметре `next_tariff_starts_at` время. |
| result.tariffication.next_tariff_type | string |  | Тип тарифа, по которому будет тарифицироваться отправление через указанное в параметре `next_tariff_starts_at` время — скидка или надбавка. |
| result.tariffication.next_tariff_charge | string |  | Сумма скидки или надбавки на следующем шаге тарификации. |
| result.tariffication.next_tariff_starts_at | string (date-time) |  | Дата и время, когда начнёт применяться новый тариф. Формат: `YYYY-MM-DDThh:mm:ss.mcsZ`. Пример: `2023-11-13T08:05:57.657Z`. |
| result.tariffication.next_tariff_charge_currency_code | string |  | Валюта нового тарифа. |
| result.tariffication_fact.defect_types | array<string> |  | Типы дефектов отправления, за которые начислили штраф. |
| result.tariffication_fact.extra_discount_rate | number (double), nullable |  | Дополнительная скидка за раннюю отгрузку в процентах. Если `null`, дополнительной скидки нет. |
| result.tariffication_fact.min_comission.amount | string |  | Сумма. |
| result.tariffication_fact.min_comission.currency | string |  | Валюта. |
| result.tariffication_fact.tariff_rate | number (double) |  | Процент тарификации. |
| result.tariffication_fact.tariff_type | string |  | Тип тарификации. |
| result.tariffication_steps | array<posting.v4.PostingFbsListResponse.Postings.TarifficationStep> |  | Этапы тарификации. |
| result.tariffication_steps[].min_charge | object (money.Money.Current_tariff_min_charge) |  |  |
| result.tariffication_steps[].tariff_charge | object (money.Money.Current_tariff_charge) |  |  |
| result.tariffication_steps[].tariff_deadline_at | string (date-time) |  | Дата и время окончания этапа тарификации. После этой даты автоматически начинается следующий этап. |
| result.tariffication_steps[].tariff_rate | number (double) |  | Процент скидки или надбавки. |
| result.tariffication_steps[].tariff_type | string |  | Тип тарификации. |
| result.tariffication_tariffs.base_tariff.amount | object (money.Money.Amount) |  |  |
| result.tariffication_tariffs.base_tariff.tariff_rate | number (double) |  | Процент тарификации. |
| result.tariffication_tariffs.base_tariff.tariff_type | string |  | Тип тарификации: - `sla_discount` — скидка; - `sla_no_discount` — нет скидки; - `sla_comission` — комиссия. |
| result.tariffication_tariffs.extra_discount.amount | object (money.Money.ExtraDiscount.Amount) |  |  |
| result.tariffication_tariffs.extra_discount.deadline_at | string (date-time) |  | Дата и время, до которых действует дополнительная скидка. |
| result.tariffication_tariffs.extra_discount.tariff_rate | number (double) |  | Дополнительная скидка в процентах. |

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
