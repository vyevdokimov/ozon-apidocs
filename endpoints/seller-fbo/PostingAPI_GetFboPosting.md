---
spec: seller
path: /v2/posting/fbo/get
method: POST
operation_id: PostingAPI_GetFboPosting
tags: [FBO]
deprecated: false
---

# POST /v2/posting/fbo/get

**operationId:** `PostingAPI_GetFboPosting`  
**Теги:** FBO  
**Статус:** актуален

**Информация об отправлении**

Возвращает информацию об отправлении по его идентификатору.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `postingGetFboPostingRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| posting_number | string | да | Номер отправления. |
| translit | boolean |  | Если включена транслитерация адреса из кириллицы в латиницу — `true`. |
| with.analytics_data | boolean |  | Передайте `true`, чтобы добавить в ответ данные аналитики. |
| with.financial_data | boolean |  | Передайте `true`, чтобы добавить в ответ финансовые данные. |
| with.legal_info | boolean |  | Передайте `true`, чтобы добавить в ответ юридическую информацию. |

## Ответы

### 200 — Информация об отправлении

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.additional_data[].key | string |  |  |
| result.additional_data[].value | string |  |  |
| result.analytics_data.city | string |  | Город доставки. Только для продавцов из СНГ. |
| result.analytics_data.delivery_type | string |  | Способ доставки. |
| result.analytics_data.is_legal | boolean |  | Получатель юридическое лицо: - `true` — юридическое лицо, - `false` — физическое лицо. |
| result.analytics_data.is_premium | boolean |  | Наличие подписки Premium. |
| result.analytics_data.payment_type_group_name | string |  | Способ оплаты: - `картой онлайн`, - `карта Ozon Банка`, - `автосписание с карты Ozon Банка при выдаче`, - `сохранённой картой при получении`, - `Система Быстрых Платежей`, - `Ozon Рассрочка`, - `оплата на расчётный счёт`, - `SberPay`, - `предоплата на стороне внешнего продавца`. |
| result.analytics_data.warehouse_id | integer (int64) |  | Идентификатор склада. |
| result.analytics_data.warehouse_name | string |  | Название склада отправки заказа. |
| result.analytics_data.client_delivery_date_begin | string (date-time) |  | Дата и время начала доставки. Только для отправлений, оформленных через [Ozon Доставку](#tag/OzonLogistics). |
| result.analytics_data.client_delivery_date_end | string (date-time) |  | Ожидаемая дата, до которой заказ будет доставлен. Только для отправлений, оформленных через [Ozon Доставку](#tag/OzonLogistics). |
| result.cancel_reason_id | integer (int64) |  | Идентификатор причины отмены отправления. |
| result.created_at | string (date-time) |  | Дата и время создания отправления. |
| result.external_order.is_external | boolean |  | `true`, если заказ с внешней платформы. |
| result.external_order.platform_name | string |  | Название платформы, с которой сделали заказ. |
| result.fact_delivery_date | string (date-time) |  | Дата фактической передачи отправления в доставку. |
| result.financial_data.cluster_from | string |  | Код региона, откуда отправляется заказ. |
| result.financial_data.cluster_to | string |  | Код региона, куда доставляется заказ. |
| result.financial_data.products | array<PostingFinancialDataProduct> |  | Список товаров в заказе. |
| result.financial_data.products | array<PostingFinancialDataProduct> |  | Список товаров в заказе. |
| result.in_process_at | string (date-time) |  | Дата и время начала обработки отправления. |
| result.is_extra_packed | boolean |  | `true`, если в отправлении есть товары, которые нужно доупаковать при отгрузке. |
| result.is_sealed | boolean |  | `true`, если в отправлении есть товары, которые нужно опломбировать при отгрузке. |
| result.legal_info.company_name | string |  | Название компании. |
| result.legal_info.inn | string |  | ИНН. |
| result.legal_info.kpp | string |  | КПП. |
| result.order_id | integer (int64) |  | Идентификатор заказа, к которому относится отправление. |
| result.order_number | string |  | Номер заказа, к которому относится отправление. |
| result.posting_number | string |  | Номер отправления. |
| result.products | array<v2PostingProduct> |  | Список товаров в отправлении. |
| result.products[].digital_codes | array<string> |  | Коды активации для услуг и цифровых товаров. |
| result.products[].name | string |  | Название товара. |
| result.products[].offer_id | string |  | Идентификатор товара в системе продавца — артикул. |
| result.products[].currency_code | string |  | Валюта ваших цен. Совпадает с валютой, которая установлена в настройках личного кабинета. Возможные значения: - `RUB` — российский рубль, - `BYN` — белорусский рубль, - `KZT` — тенге, - `EUR` — евро, - `USD` — доллар США, - `CNY` — юань. |
| result.products[].price | string |  | Цена товара. |
| result.products[].is_marketplace_buyout | boolean |  | `true`, если Ozon выкупил товар. [Подробнее о выкупе товаров в Базе знаний продавца](https://seller-edu.ozon.ru/commissions-tariffs/commissions-tariffs-ozon/prodaji-tovarov-v-eaes-i-drugie-strany#какие-товары-выкупает-ozon) |
| result.products[].quantity | integer (int64) |  | Количество товара в отправлении. |
| result.products[].sku | integer (int64) |  | Идентификатор товара в системе Ozon — SKU. |
| result.status | string |  | Статус отправления: - `awaiting_packaging` — ожидает упаковки, - `awaiting_deliver` — ожидает отгрузки, - `delivering` — доставляется, - `delivered` — доставлено, - `cancelled` — отменено. |
| result.substatus | string |  | Подстатус отправления: - `posting_split_pending`, `posting_created` — создано; - `posting_packing` — на упаковке; - `posting_transferring_to_delivery` — передаётся в доставку; - `posting_on_way_to_city` — на пути в город доставки; - `posting_returned_to_warehouse` — возвращено на склад; - `posting_transferred_to_courier_service` — передаётся в службу доставки; - `posting_in_courier_service` — курьер в пути; - `posting_on_way_to_pickup_point` — в пути в пункт выдачи; - `posting_in_pickup_point` — в пункте выдачи; - `posting_delivered` — доставлено курьером; - `posting_received` — получено в пу… |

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
