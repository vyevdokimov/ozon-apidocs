---
spec: performance
path: /api/client/campaign/{campaignId}/deactivate
method: POST
operation_id: DeactivateCampaign
tags: [Ad, Edit]
deprecated: false
---

# POST /api/client/campaign/{campaignId}/deactivate

**operationId:** `DeactivateCampaign`  
**Теги:** Ad, Edit  
**Статус:** актуален

**Выключить кампанию**

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| campaignId | path | string (uint64) | да | Идентификатор кампании. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Кампания деактивирована

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| id | string (uint64) |  | Идентификатор кампании. |
| autostopStatus | object (advcamptypeAutostopStatus) |  |  |
| isAutocreated | boolean |  | `true`, если кампания создана автоматически. |
| paymentType | object (camptypeCampaignType) |  |  |
| title | string |  | Название кампании. |
| state | object (extcampaignCampaignState) |  |  |
| fromDate | string |  | Дата старта рекламной кампании. |
| toDate | string |  | Дата завершения рекламной кампании. |
| budget | string (uint64) |  | Бюджет рекламной кампании. Единица измерения — одна миллионная доля рубля, округляется до копеек. Например, значение `1 000 000` в параметре равно 1 рублю. |
| dailyBudget | string (uint64) |  | Дневной бюджет рекламной кампании. Единица измерения — одна миллионная доля рубля, округляется до копеек. Например, значение `1 000 000` в параметре равно 1 рублю. |
| weeklyBudget | string (uint64) |  | Недельный бюджет рекламной кампании. Единица измерения — одна миллионная доля рубля, округляется до копеек. Например, значение `1 000 000` в параметре равно 1 рублю. |
| placement | object (extcampaignProductCampaignPlacement) |  |  |
| productAutopilotStrategy | string |  | Стратегия, которая используется для кампании: - `MAX_CLICKS` — автостратегия для Поиска и рекомендаций; - `TOP_MAX_CLICKS` — автостратегия для Поиска; - `TARGET_BIDS` — средняя стоимость клика для Поиска и рекомендаций; - `TOP_PROMOTION` — вывод в топ; - `TARGET_CIR` — целевой расход. |
| autopilot.categoryId | string (uint64) |  | Идентификатор категории. |
| autopilot.skuAddMode | string |  | Разрешение на автоматическое добавление товаров категории, указанной в `categoryId`, в кампании со стратегией `MAX_VIEWS`: - `PRODUCT_CAMPAIGN_SKU_ADD_MODE_UNKNOWN` — стратегия добавления товаров в кампанию не установлена; - `PRODUCT_CAMPAIGN_SKU_ADD_MODE_MANUAL` — добавлять товары в кампанию можно только вручную; - `PRODUCT_CAMPAIGN_SKU_ADD_MODE_AUTO` — можно добавлять товары категории `categoryId` в кампанию автоматически. Если тип разрешения пустой или было передано `PRODUCT_CAMPAIGN_SKU_ADD_MODE_UNKNOWN`, добавлять товары в кампанию можно только вручную. Для кампаний без стратегии `MAX_VI… |
| createdAt | string (date-time) |  | Дата создания кампании в формате RFC3339. |
| updatedAt | string (date-time) |  | Дата обновления кампании в формате RFC3339. |
| productCampaignMode | string |  | Режим создания и управления товарной рекламной кампанией: - `PRODUCT_CAMPAIGN_MODE_AUTO` — автоматически; - `PRODUCT_CAMPAIGN_MODE_MANUAL` — вручную. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
