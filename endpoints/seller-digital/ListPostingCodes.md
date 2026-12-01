---
spec: seller
path: /v1/posting/digital/list
method: POST
operation_id: ListPostingCodes
tags: [Digital]
deprecated: true
---

# POST /v1/posting/digital/list

**operationId:** `ListPostingCodes`  
**Теги:** Digital  
**Статус:** устарел (deprecated)

**Получить список отправлений**

С 31 августа 2026 года метод будет отключён. Переключитесь на /v2/posting/digital/list . Возвращает список отправлений, по которым нужно загрузить коды цифровых товаров. Метод доступен только продавцам, работающим с цифровыми товарами. Чтобы получить список отправлений в любом статусе, воспользуйтесь методом [/v2/posting/fbo/list](#operation/PostingAPI_GetFboPostingList).

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1ListPostingCodesRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| dir | object (DirEnum) |  |  |
| filter.posting_number | array<string> |  | Номер отправления. |
| filter.since | string (date-time) |  | Начало периода в формате `YYYY-MM-DD`. |
| filter.to | string (date-time) |  | Конец периода в формате `YYYY-MM-DD`. |
| limit | integer (int64) |  | Количество значений в ответе: - максимум — 1000, - минимум — 1. |
| offset | integer (int64) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. Максимальное значение — 20000. |
| with.analytics_data | boolean |  | Передайте `true`, чтобы добавить в ответ данные аналитики. |
| with.financial_data | boolean |  | Передайте `true`, чтобы добавить в ответ финансовые данные. |
| with.legal_info | boolean |  | Передайте `true`, чтобы добавить в ответ юридическую информацию. |

## Ответы

### 200 — Список отправлений

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result | array<ListPostingCodesResponsePosting> |  | Список отправлений. |
| result[].additional_data | array<PostingAdditionalDataItem> |  | Дополнительные параметры. |
| result[].additional_data | array<PostingAdditionalDataItem> |  | Дополнительные параметры. |
| result[].analytics_data.city | string |  | Город доставки. Только для отправлений rFBS и продавцов из СНГ. |
| result[].analytics_data.delivery_type | string |  | Способ доставки. |
| result[].analytics_data.is_legal | boolean |  | Признак, что получатель юридическое лицо: - `true` — юридическое лицо, - `false` — физическое лицо. |
| result[].analytics_data.is_premium | boolean |  | Наличие подписки Premium. |
| result[].analytics_data.payment_type_group_name | string |  | Способ оплаты: - `картой онлайн`, - `карта Ozon Банка`, - `автосписание с карты Ozon Банка при выдаче`, - `сохранённой картой при получении`, - `Система Быстрых Платежей`, - `Ozon Рассрочка`, - `оплата на расчётный счёт`, - `SberPay`. |
| result[].analytics_data.region | string |  | Регион доставки. Только для отправлений rFBS. |
| result[].analytics_data.warehouse_id | integer (int64) |  | Идентификатор склада. |
| result[].analytics_data.warehouse_name | string |  | Название склада. |
| result[].cancel_reason_id | integer (int64) |  | Идентификатор причины отмены отправления. |
| result[].created_at | string (date-time) |  | Дата и время создания отправления. |
| result[].financial_data.cluster_from | string |  | Код региона, откуда отправляется заказ. |
| result[].financial_data.cluster_to | string |  | Код региона, куда доставляется заказ. |
| result[].financial_data.products | array<PostingFinancialDataProduct> |  | Список товаров в заказе. |
| result[].in_process_at | string (date-time) |  | Дата и время начала обработки отправления. |
| result[].legal_info.company_name | string |  | Название компании. |
| result[].legal_info.inn | string |  | ИНН. |
| result[].legal_info.kpp | string |  | КПП. |
| result[].order_id | integer (int64) |  | Идентификатор заказа, к которому относится отправление. |
| result[].order_number | string |  | Номер заказа, к которому относится отправление. |
| result[].posting_number | string |  | Номер отправления. |
| result[].products | array<PostingPostingProduct> |  | Список товаров в отправлении. |
| result[].products | array<PostingPostingProduct> |  | Список товаров в отправлении. |
| result[].status | string |  | Статус отправления: `awaiting_packaging` — ожидает упаковки. |
| result[].waiting_deadline_for_digital_code | string (date-time) |  | Время, до которого нужно передать коды цифровых товаров. Передайте коды цифровых товаров с помощью метода [/v1/posting/digital/codes/upload](#operation/UploadPostingCodes). |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
