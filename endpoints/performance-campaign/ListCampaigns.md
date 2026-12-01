---
spec: performance
path: /api/client/campaign
method: GET
operation_id: ListCampaigns
tags: [Campaign]
deprecated: false
---

# GET /api/client/campaign

**operationId:** `ListCampaigns`  
**Теги:** Campaign  
**Статус:** актуален

**Список кампаний**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| campaignIds | query | array<string> |  | Список идентификаторов кампаний, для которых необходимо вывести информацию. Если передать значение, то в ответе будет информация по кампаниям, которые указаны в поле `campaigns`. Если поле пустое, информация будет отдана по всем кампаниям. |
| advObjectType | query | string |  | Тип рекламируемой кампании: - `SKU` — Оплата за клик; - `BANNER` — Баннерная рекламная кампания; - `SEARCH_PROMO` — Оплата за заказ; - `VIDEO_BANNER` — Видеобаннер. [Подробнее о типах рекламных кампаний](https://seller-edu.ozon.ru/docs/advertising/reklamnye-kampanii.html) |
| state | query | string |  | Состояние кампании. Возможные значения: - `CAMPAIGN_STATE_RUNNING` — активная кампания; - `CAMPAIGN_STATE_PLANNED` — кампания, сроки проведения которой ещё не наступили; - `CAMPAIGN_STATE_STOPPED` — кампания, приостановленная из-за нехватки бюджета; - `CAMPAIGN_STATE_INACTIVE` — кампания, остановленная владельцем; - `CAMPAIGN_STATE_ARCHIVED` — архивная кампания; - `CAMPAIGN_STATE_MODERATION_DRAFT` — отредактированная кампания до отправки на модерацию; - `CAMPAIGN_STATE_MODERATION_IN_PROGRESS` — кампания, отправленная на модерацию; - `CAMPAIGN_STATE_MODERATION_FAILED` — кампания, непрошедшая м… |
| page | query | integer (int64) |  | Номер страницы. Пагинация начинается с единицы. |
| pageSize | query | integer (int64) |  | Размер страницы. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Список всех кампаний

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| list | array<extcampaignCampaignInList> |  | Список кампаний. |
| list[].id | string (uint64) |  | Идентификатор кампании. |
| list[].paymentType | object (camptypeCampaignTypeInList) |  |  |
| list[].title | string |  | Название кампании. |
| list[].state | object (extcampaignCampaignState) |  |  |
| list[].advObjectType | string |  | Тип рекламируемой кампании: - `SKU` — Оплата за клик; - `BANNER` — Баннерная рекламная кампания; - `SEARCH_PROMO` — Оплата за заказ; - `VIDEO_BANNER` — Видеобаннер. |
| list[].fromDate | string |  | Дата старта рекламной кампании. |
| list[].toDate | string |  | Дата завершения рекламной кампании. |
| list[].autostopStatus | object (advcamptypeAutostopStatus) |  |  |
| list[].isAutocreated | boolean |  | `true`, если кампания создана автоматически. |
| list[].budget | string (uint64) |  | Бюджет рекламной кампании. Единица измерения — одна миллионная доля рубля, округляется до копеек. Например, значение `1 000 000` в параметре равно 1 рублю. |
| list[].dailyBudget | string (uint64) |  | Дневной бюджет рекламной кампании. Единица измерения — одна миллионная доля рубля, округляется до копеек. Например, значение `1 000 000` в параметре равно 1 рублю. |
| list[].weeklyBudget | string (uint64) |  | Недельный бюджет рекламной кампании. Единица измерения — одна миллионная доля рубля, округляется до копеек. Например, значение `1 000 000` в параметре равно 1 рублю. |
| list[].placement | object (extcampaignProductCampaignInListPlacement) |  |  |
| list[].productAutopilotStrategy | string |  | Стратегия, которая используется для кампании: - `MAX_VIEWS` — максимальное количество показов; - `MAX_CLICKS` — автостратегия для Поиска и рекомендаций; - `TOP_MAX_CLICKS` — автостратегия для Поиска; - `TAKEOVER` — спецразмещение для Поиска; - `TOP_PROMOTION` — вывод в топ; - `TARGET_BIDS` — средняя стоимость клика для Поиска и рекомендаций; - `TARGET_CIR` — целевой расход; - `NO_AUTO_STRATEGY` — автостратегия не используется. |
| list[].autopilot.categoryId | string (uint64) |  | Идентификатор категории. |
| list[].autopilot.skuAddMode | string |  | Разрешение на автоматическое добавление товаров категории, указанной в `categoryId`, в кампании со стратегией `MAX_VIEWS`: - `PRODUCT_CAMPAIGN_SKU_ADD_MODE_UNKNOWN` — стратегия добавления товаров в кампанию не установлена; - `PRODUCT_CAMPAIGN_SKU_ADD_MODE_MANUAL` — добавлять товары в кампанию можно только вручную; - `PRODUCT_CAMPAIGN_SKU_ADD_MODE_AUTO` — можно добавлять товары категории `categoryId` в кампанию автоматически. Если тип разрешения пустой или было передано `PRODUCT_CAMPAIGN_SKU_ADD_MODE_UNKNOWN`, добавлять товары в кампанию можно только вручную. Для кампаний без стратегии `MAX_VI… |
| list[].createdAt | string (date-time) |  | Дата создания кампании в формате RFC3339. |
| list[].updatedAt | string (date-time) |  | Дата обновления кампании в формате RFC3339. |
| list[].productCampaignMode | string |  | Режим создания и управления товарной рекламной кампанией: - `PRODUCT_CAMPAIGN_MODE_AUTO` — автоматически; - `PRODUCT_CAMPAIGN_MODE_MANUAL` — вручную. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
