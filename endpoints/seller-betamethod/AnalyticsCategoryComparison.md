---
spec: seller
path: /v1/analytics/category/comparison
method: POST
operation_id: AnalyticsCategoryComparison
tags: [BetaMethod]
deprecated: false
---

# POST /v1/analytics/category/comparison

**operationId:** `AnalyticsCategoryComparison`  
**Теги:** BetaMethod  
**Статус:** актуален

**Получить информацию о сравнении категорий**

Соответствует разделу [**Аналитика → Категории**](https://seller.ozon.ru/app/analytics/what-to-sell/categories-comparison) в личном кабинете. Метод доступен продавцам с подпиской [Premium Pro](https://seller-edu.ozon.ru/libra/seller-rating/podpiska-premium-pro). Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2347-Novyi-metod-dlia-polucheniia-otcheta-Sravnenie-kategorii/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `analytics.v1.AnalyticsCategoryComparisonRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| filter.brand_ids | array<string> |  | Список идентификаторов бренда. Вернётся информация только по обороту указанных брендов. |
| filter.category.category_id | integer (int32) | да | Идентификатор категории. |
| filter.category.category_type | object (analytics.v1.AnalyticsCategoryComparisonRequest.Filter.Category.CategoryType.Enum) | да |  |
| filter.category.is_own | boolean |  | `true`, чтобы получить только категории, по которым были продажи. |
| filter.clothing_for | array<analytics.v1.AnalyticsCategoryComparisonRequest.Filter.ClothingFor.Enum> |  | Пол: - `MALE` — мужской; - `FEMALE` — женский; - `BOYS` — мальчики, детская одежда; - `GIRLS` — девочки, детская одежда. Указывайте параметр для категорий «Обувь», «Одежда», «Галантерея и аксессуары» и «Ювелирные изделия». |
| filter.clothing_for | array<analytics.v1.AnalyticsCategoryComparisonRequest.Filter.ClothingFor.Enum> |  | Пол: - `MALE` — мужской; - `FEMALE` — женский; - `BOYS` — мальчики, детская одежда; - `GIRLS` — девочки, детская одежда. Указывайте параметр для категорий «Обувь», «Одежда», «Галантерея и аксессуары» и «Ювелирные изделия». |
| filter.price_segment.from | integer (int32) |  | Начало диапазона. |
| filter.price_segment.to | integer (int32) |  | Конец диапазона. |
| filter.seller_ids | array<string> |  | Список идентификаторов продавца. Вернётся информация только по обороту указанных продавцов. |
| group | object (analytics.v1.AnalyticsCategoryComparisonRequest.Group.Enum) |  |  |
| limit | integer (uint64) |  | Количество значений в ответе. |
| metric | object (analytics.v1.AnalyticsCategoryComparisonRequest.Metric.Enum) |  |  |
| offset | integer (uint64) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. |
| period | object (analytics.v1.AnalyticsCategoryComparisonRequest.Period.Enum) | да |  |
| sort | object (analytics.v1.AnalyticsCategoryComparisonRequest.Sort.Enum) | да |  |

## Ответы

### 200 — Информация о сравнении категорий

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| has_next | boolean |  | `true`, если в ответе вернулись не все значения. |
| items | array<analytics.v1.AnalyticsCategoryComparisonResponse.Item> |  | Массив данных. |
| items[].id | string |  | Идентификатор продавца, бренда или категории. |
| items[].label | string |  | Название продавца, бренда или категории. |
| items[].max_rating | integer (uint64) |  | Максимальный рейтинг. |
| items[].metric_aiv | number (double) |  | Средняя цена. |
| items[].metric_aiv_growth | number (double) |  | Динамика средней цены. |
| items[].metric_brands | integer (uint64) |  | Количество брендов. |
| items[].metric_buyout | number (double) |  | Доля выкупа. |
| items[].metric_category_share | number (double) |  | Доля в категории. |
| items[].metric_clusters | integer (uint64) |  | Количество кластеров доставки. |
| items[].metric_gmv | number (double) |  | Сумма заказов. |
| items[].metric_gmv_growth | number (double) |  | Динамика суммы заказов. |
| items[].metric_items | integer (uint64) |  | Количество заказанных товаров. |
| items[].metric_leader_share | number (double) |  | Доля топ-5 продавцов. |
| items[].metric_sellers | integer (uint64) |  | Количество продавцов. |
| items[].rating | integer (uint64) |  | Позиция продавца в рейтинге. |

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
