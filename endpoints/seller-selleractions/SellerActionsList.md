---
spec: seller
path: /v1/seller-actions/list
method: POST
operation_id: SellerActionsList
tags: [SellerActions]
deprecated: false
---

# POST /v1/seller-actions/list

**operationId:** `SellerActionsList`  
**Теги:** SellerActions  
**Статус:** актуален

**Получить список акций**

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/1872-Novye-metody-dlia-raboty-s-aktsiiami-sellera) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v1SellerActionsListRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| action_ids | array<string> |  | Идентификаторы акций. |
| action_type | array<SellerActionsListRequestActionTypeEnum> |  | Механика акции: - `DISCOUNT` — скидка; - `VOUCHER_DISCOUNT` — скидка по промокоду; - `DISCOUNT_WITH_CONDITION` — скидка от суммы заказа; - `INSTALLMENT` — беспроцентная рассрочка; - `INDIVIDUAL_DISCOUNT_BY_PRODUCTS` — бонусы продавца; - `OZON_ACCOUNT_DISCOUNT` — повышенная скидка с картой Ozon Банка; - `MULTI_LEVEL_DISCOUNT_ON_AMOUNT` — многоуровневая скидка от суммы. |
| action_type | array<SellerActionsListRequestActionTypeEnum> |  | Механика акции: - `DISCOUNT` — скидка; - `VOUCHER_DISCOUNT` — скидка по промокоду; - `DISCOUNT_WITH_CONDITION` — скидка от суммы заказа; - `INSTALLMENT` — беспроцентная рассрочка; - `INDIVIDUAL_DISCOUNT_BY_PRODUCTS` — бонусы продавца; - `OZON_ACCOUNT_DISCOUNT` — повышенная скидка с картой Ozon Банка; - `MULTI_LEVEL_DISCOUNT_ON_AMOUNT` — многоуровневая скидка от суммы. |
| limit | integer (uint64) | да | Количество значений на странице. |
| offset | integer (uint64) |  | Количество элементов, которое будет пропущено в ответе. Например, если `offset = 10`, то ответ начнётся с 11-го найденного элемента. |
| search | string |  | Поиск по названию акции. |
| status | array<SellerActionsListRequestStatusEnum> |  | Статус акции: - `ACTIVE` — активна; - `ENDED` — завершена; - `PLANNED` — запланирована; - `PAUSED` — приостановлена. |
| status | array<SellerActionsListRequestStatusEnum> |  | Статус акции: - `ACTIVE` — активна; - `ENDED` — завершена; - `PLANNED` — запланирована; - `PAUSED` — приостановлена. |

## Ответы

### 200 — Список акций

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| actions | array<SellerActionsListResponseAction> |  | Список акций. |
| actions[].action_id | integer (uint64) |  | Идентификатор акции. |
| actions[].action_parameters.addresses | array<string> |  | Список адресов. |
| actions[].action_parameters.auto_stop_action_reason | object (ParameterAutoStopActionReasonEnum) |  |  |
| actions[].action_parameters.budget | number (double) |  | Бюджет акции. Если бюджет закончится, акция остановится. |
| actions[].action_parameters.budget_spent | number (double) |  | Расходы бюджета акции. |
| actions[].action_parameters.date_end | string (date-time) |  | Дата и время окончания акции. |
| actions[].action_parameters.date_start | string (date-time) |  | Дата и время начала акции. |
| actions[].action_parameters.discount_levels | array<ParameterDiscountLevels> |  | Уровни скидки. |
| actions[].action_parameters.discount_type | object (ActionParameterDiscountTypeEnum) |  |  |
| actions[].action_parameters.discount_value | number (float) |  | Размер скидки. Если механика акции «Беспроцентная рассрочка», вернётся период рассрочки. |
| actions[].action_parameters.is_legal_entities_segment | boolean |  | `true`, если акция для юридических лиц. |
| actions[].action_parameters.min_action_percent | number (float) |  | Минимальный процент скидки. |
| actions[].action_parameters.min_order_amount | number (double) |  | Сумма заказа, с которой действует скидка. |
| actions[].action_parameters.picked_segments | array<ParameterPickedSegment> |  | Список сегментов аудиторий. |
| actions[].action_parameters.status | object (SellerActionsListRequestStatusEnum) |  |  |
| actions[].action_parameters.title | string |  | Название акции. |
| actions[].action_parameters.type | object (SellerActionsListRequestActionTypeEnum) |  |  |
| actions[].action_parameters.voucher_parameters | object (ActionParameterVoucherParameter) |  |  |
| actions[].action_parameters.warehouses | array<string> |  | Список складов. |
| actions[].allow_delete | boolean |  | `true`, если акцию можно удалить. |
| actions[].highlight_url | string |  | Ссылка на хайлайт. |
| actions[].is_editable | boolean |  | `true`, если акцию можно редактировать. |
| actions[].is_participated | boolean |  | `true`, если в акцию был добавлен хотя бы 1 товар. |
| actions[].is_turn_on | boolean |  | `true`, если акция включена. |
| actions[].sku_count | integer (uint64) |  | Общее количество товаров в акции. |
| total | integer (uint64) |  | Общее количество акций. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
