---
spec: seller
path: /v2/posting/digital/list
method: POST
operation_id: PostingDigitalList
tags: [BetaMethod]
deprecated: false
---

# POST /v2/posting/digital/list

**operationId:** `PostingDigitalList`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить список отправлений**

Возвращает список отправлений, по которым нужно загрузить коды цифровых товаров. Метод доступен только продавцам, которые работают с цифровыми товарами. Чтобы получить список отправлений в любом статусе, используйте метод [/v3/posting/fbo/list](#operation/PostingFboList). Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2050-Novyi-beta-metod-dlia-postingov-s-zagruzkoi-kodov-tsifrovykh-tovarov-v-Seller-API/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `posting.v2.PostingDigitalListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| filter.order_numbers | array<string> |  | Номера заказов, к которым относятся отправления. |
| filter.posting_numbers | array<string> |  | Идентификаторы отправлений. |
| filter.since | string (date-time) |  | Начало периода. |
| filter.to | string (date-time) |  | Конец периода. |
| limit | integer (int64) |  | Количество значений в ответе. |
| sort_dir | object (posting.v2.PostingDigitalListRequest.SortDir.Enum) |  |  |
| with.analytics_data | boolean |  | `true`, чтобы добавить в ответ данные аналитики. |
| with.financial_data | boolean |  | `true`, чтобы добавить в ответ финансовые данные. |
| with.legal_info | boolean |  | `true`, чтобы добавить в ответ юридическую информацию. |

## Ответы

### 200 — Список отправлений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| cursor | string |  | Указатель для выборки следующих данных. |
| has_next | boolean |  | `true`, если в ответе вернулись не все отправления. |
| postings | array<posting.v2.PostingDigitalListResponse.Postings> |  | Список отправлений. |
| postings[].additional_data | array<posting.v2.PostingDigitalListResponse.Postings.AdditionalData> |  | Дополнительные параметры. |
| postings[].additional_data | array<posting.v2.PostingDigitalListResponse.Postings.AdditionalData> |  | Дополнительные параметры. |
| postings[].analytics_data.city | string |  | Город доставки. Только для отправлений rFBS и продавцов из СНГ. |
| postings[].analytics_data.delivery_type | string |  | Способ доставки. |
| postings[].analytics_data.is_legal | boolean |  | `true`, если получатель юридическое лицо. |
| postings[].analytics_data.is_premium | boolean |  | `true`, если у получателя есть подписка Premium. |
| postings[].analytics_data.payment_type_group_name | string |  | Способ оплаты: - `картой онлайн`; - `карта Ozon Банка`; - `автосписание с карты Ozon Банка при выдаче`; - `сохранённой картой при получении`; - `Система Быстрых Платежей`; - `Ozon Рассрочка`; - `оплата на расчётный счёт`; - `SberPay`; - `предоплата на стороне внешнего продавца`. |
| postings[].analytics_data.region | string |  | Регион доставки. Только для отправлений rFBS. |
| postings[].analytics_data.warehouse_id | integer (int64) |  | Идентификатор склада. |
| postings[].analytics_data.warehouse_name | string |  | Название склада отправки заказа. |
| postings[].cancel_reason_id | integer (int64) |  | Идентификатор причины отмены отправления. |
| postings[].cancellation.cancellation_initiator | string |  | Инициатор отмены: - `Продавец`, - `Клиент`, - `Покупатель`, - `Ozon`, - `Система`, - `Служба доставки`. |
| postings[].cancellation.cancellation_type | string |  | Тип отмены: - `seller` — отменено продавцом; - `client` или `customer` — отменено покупателем; - `ozon` — отменено Ozon; - `system` — отменено системой; - `delivery` — отменено службой доставки. |
| postings[].created_at | string (date-time) |  | Дата и время создания отправления. |
| postings[].external_order.is_external | boolean |  | `true`, если заказ с внешней платформы. |
| postings[].external_order.platform_name | string |  | Название платформы, с которой сделали заказ. |
| postings[].financial_data.cluster_from | string |  | Код региона, откуда отправляется заказ. |
| postings[].financial_data.cluster_to | string |  | Код региона, куда доставляется заказ. |
| postings[].financial_data.products | array<posting.v2.PostingDigitalListResponse.Postings.FinancialData.Products> |  | Список товаров в заказе. |
| postings[].in_process_at | string (date-time) |  | Дата и время начала обработки отправления. |
| postings[].legal_info.company_name | string |  | Название компании. |
| postings[].legal_info.inn | string |  | ИНН. |
| postings[].legal_info.kpp | string |  | КПП. |
| postings[].order_id | integer (int64) |  | Идентификатор заказа, к которому относится отправление. |
| postings[].order_number | string |  | Номер заказа, к которому относится отправление. |
| postings[].posting_number | string |  | Номер отправления. |
| postings[].products | array<posting.v2.PostingDigitalListResponse.Postings.Products> |  | Список товаров в отправлении. |
| postings[].products | array<posting.v2.PostingDigitalListResponse.Postings.Products> |  | Список товаров в отправлении. |
| postings[].status | string |  | Статус отправления: `awaiting_packaging` — ожидает упаковки. |
| postings[].waiting_deadline_for_digital_code | string (date-time) |  | Время, до которого нужно передать коды цифровых товаров. Передайте коды цифровых товаров с помощью метода [/v1/posting/digital/codes/upload](#operation/UploadPostingCodes). |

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
