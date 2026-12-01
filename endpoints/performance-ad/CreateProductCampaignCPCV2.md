---
spec: performance
path: /api/client/campaign/cpc/v2/product
method: POST
operation_id: CreateProductCampaignCPCV2
tags: [Ad]
deprecated: false
---

# POST /api/client/campaign/cpc/v2/product

**operationId:** `CreateProductCampaignCPCV2`  
**Теги:** Ad  
**Статус:** актуален

**Создать кампанию с оплатой за клики**

Метод для создания товарной рекламной кампании с оплатой за клики. При успешном выполнении запроса в поле `campaignId` ответа будет идентификатор созданной кампании.

## Параметры

Параметров нет.

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Кампания создана

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| campaignId | string (uint64) |  | Идентификатор кампании. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
