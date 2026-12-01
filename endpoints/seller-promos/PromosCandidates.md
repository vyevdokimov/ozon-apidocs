---
spec: seller
path: /v1/actions/candidates
method: POST
operation_id: PromosCandidates
tags: [Promos]
deprecated: true
---

# POST /v1/actions/candidates

**operationId:** `PromosCandidates`  
**Теги:** Promos  
**Статус:** устарел (deprecated)

**Список доступных для акции товаров**

13 октября 2026 года отключим метод. Переключитесь на /v2/actions/candidates . Метод для получения списка товаров, которые могут участвовать в акции, по её идентификатору.

## Параметры

Параметров нет.

## Тело запроса

Схема: `seller_apiGetSellerProductV1Request`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_id | number (double) | да | Идентификатор акции. Можно получить с помощью метода [/v1/actions](#operation/Promos). |
| limit | number (double) |  | Количество ответов на странице. По умолчанию — 100. |
| last_id | number (double) |  | Идентификатор последнего значения на странице. При первом запросе оставьте это поле пустым. |

## Ответы

### 200 — Список товаров

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.products | array<seller_apiProduct> |  | Список товаров. |
| result.products[].id | number (double) |  | Идентификатор товара в системе Ozon — `product_id`. |
| result.products[].price | number (double) |  | Текущая цена товара без скидки. |
| result.products[].action_price | number (double) |  | Цена товара по акции. |
| result.products[].alert_max_action_price_failed | boolean |  | `true`, если цена товара выше рекомендуемой. Товар отмечен красным и может быть исключён из акции. |
| result.products[].alert_max_action_price | number (double) |  | Рекомендуемая цена товара по акции. |
| result.products[].max_action_price | number (double) |  | Максимально возможная цена товара по акции. |
| result.products[].add_mode | string |  | Тип добавления товара в акцию: автоматически или вручную продавцом. |
| result.products[].min_stock | number (double) |  | Минимальное число единиц товара в акции типа «Скидка на сток». |
| result.products[].stock | number (double) |  | Число единиц товара в акции типа «Скидка на сток». |
| result.products[].current_boost | number (double) |  | Размер бустинга товара. |
| result.products[].price_min_elastic | number (double) |  | Цена товара для минимального размера бустинга. |
| result.products[].price_max_elastic | number (double) |  | Цена товара для максимального размера бустинга. |
| result.products[].min_boost | number (double) |  | Минимальный размер бустинга в процентах. |
| result.products[].max_boost | number (double) |  | Максимальный размер бустинга в процентах. |
| result.total | number (double) |  | Общее количество товаров, которое доступно для акции. |
| result.last_id | number (double) |  | Идентификатор последнего значения на странице. Чтобы получить следующие значения, передайте полученное значение в следующем запросе в параметре `last_id`. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
